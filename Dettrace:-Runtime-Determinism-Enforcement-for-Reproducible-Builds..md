## How Dettrace works? Overview
Dettrace uses `ptrace` with `seccomp` and `eBPF` to intercept only a subset of the system calls.
Simply, any process may be ran inside ptrace as `dettrace ./program <arg1> ... <argN>`.

We will refer to `dettrace` as the _tracer_ and `./program` as the _tracee_.

### Containerization
In order to have a more portable environment, we use Linux namespaces to give our process their own environments. We use mount, pid, user, network, and IPC namespaces. The user namespace allows processes to think they have sudo access, furthermore it allows us to run many system calls that would usually require `CAP_SYS_ADMIN` to work. Lastly, it abstracts over uids, euids, gids, etc. This keeps `dettrace` userspace with no privileges necessary. Furthermore, we control the filesystem by using mount namespaces only mounting certain directories, and bind mounting several files of our own. To determinize `/dev/urandom`, we set up a chroot, with our own `/dev/urandom` file bind mounted on top. Pid namespaces allows for deterministic process pids. Network namespaces allow all ports to seem available to a process.

### Ptrace
Ptrace is a system call for tracing events on another process. Ptrace has several options for which kinds of events it should intercept: system calls, signals, fork events, execve events, etc. Ptrace stops before and after every system call to allow arbitrary code to run on the tracee. The tracer may query for the state of the tracee by using PTRACE_GETREGS, this fills a struct representing the register state of the tracee. Arguments may be changed by writing to the tracee's register struct. Furthermore arbitrary memory may be read/written to using PTRACE_PEEK/PTRACE_POKE respectively. This only allows a single word (32 bits) to be written to or read. Instead, for large writes or reads we may use `process_vm_readv`, `process_vm_writev`.

### Seccomp + eBPF
Seccomp is a system call for secure computation. By itself, it is not very useful. It only allows for `read`, `write`, and `exit`. However, when combined with eBPF (extended Berkley Packet Filter) it allows us to chose which system calls to allow or disallow. This can be combined with `ptrace` to choose which system calls ptrace will intercept. eBPF implements a very low level virtual machine which is ran by the kernel, instead we use `libseccomp` a higher level library that wraps seccomp + eBPF.

### System Call Interception
1) Setup containerization, turn off ASLR, and setup a `seccomp` filter (see relevant sections above). Note since all these actions are at the kernel process level, they are persistent through execs and clones.
2) Use `execvpe` to call the shell to expand `./program` this is needed to find programs anywhere in `$PATH`.
2) Ptrace is started checking for both system call and seccomp events. This is configured through `ptracer::setOptions()`
3) For every system call the tracee makes, the kernel checks the seccomp filter that has been installed for the current process. For all system calls, we set up a whitelist, these system calls are allowed through with no further interception. This allows for very low overhead for system calls which we know are deterministic, e.g. `chdir`. If the system call needs to be determinized, e.g. `getrandom`, we set up a seccomp rule using `SCMP_ACT_TRACE(systemCall)`, this will send a `PTRACE_EVENT_SECCOMP` to the tracer through ptrace which we can then intercept. Lastly, system calls that have not been implemented also cause seccomp to send a `SCMP_ACT_TRACE(MAX_UINT16)` event. By convention the tracer checks for `MAX_UINT16` and throws an exception.
4) Seccomp + BPF only allows interception on system call "pre" events. That is, before the system call is executed we can chose to run our code. After intercepting a system call, if the post hook needs to be ran, we continue ptrace with PTRACE_SYSCALL, which will return on the name system call event, i.e. always the post system call event.

## Adding New System Calls
To add a new unsupported system call:

1) If the system call requires no interception, please add a new rule for the eBPF filter in seccomp::loadRules(bool debug) as `noInterception(SYS_name)`;

2) If the system call requires interception from the tracer: add a rule `interception(SYS_name)` same as step 1). Seccomp will now inform ptrace whenever this system call is called. Some system calls are special cases, like `access`, for extra debugging output, we want it intercepted if the debug flag is set. Use `interception(SYS_name, debug)`, for this. Where `debug` is the parameter passed the `loadRules()` function.
3) In dettraceSystemCall create a declaration for your new system call that derives from systemCall:
```cpp
// In include/systemCall.hpp
class systemCall{
public:
  systemCall(long syscallNumber, string syscallName);
  virtual bool handleDetPre(state& s, ptracer& t);
  virtual void handleDetPost(state& s, ptracer& t);

  const string syscallName;
  const long syscallNumber;
};
```
The default implementations of `handleDetPre` is to merely return `true`, for `handleDetPost` it is empty. This is useful as you only have to override the functions you need. E.g. many system calls have no work needed in the pre-hook so just override the post-hook.
```cpp
// In include/dettraceSystemCall.hpp
class yourSystemCall : public systemCall{
public:
  using systemCall::systemCall; // Always needed
  void handleDetPost(state& s, ptracer& t) override;
};
```

4) Now, implement the body in `src/dettraceSystemCalls.cpp`. The default declarations avoid a lot of boiler plate that was needed before.

5) Now add a line to the switch statement `execution::getSystemCall(int syscallNumber, string syscallName)` in `src/execution.cpp`.
```cpp
case SYS_yourSystemCall:
      return make_unique<yourSystemCallSystemCall>(syscallNumber, syscallName);
```

After this, your system call should _just work_™.
## Overview Of Classes:

### seccomp
Abstracts over seccomp + eBPF. Loads the defined filter into the kernel and knows how to communicate with the ptrace class.
### dettraceSystemCall
All implemented system calls that derive from systeCall go here. See above for implementing new sytem calls.
### execution
This class abstract over a program execution. It runs a program, intercepting all relevant system calls, signals, as well as running the child processes.
### logger
Logs events in dettrace. Prints events based on `--debug N` flag, where higher numbers provide more verbosity (from [0, 5].
### ptracer
Class that abstracts over the underlying implementations of `ptrace` and provides a higher level API. ptrace::setOptions() sets which events to intercept on.
### state
Process specific state that is passed to all system call pre and post hooks.
### systemCall
This is the abstract representation of a system call. Actual system calls should derive from this class. It provides default implementations for the pre and post hook to avoid too much boiler plate. Base classes should also derive the constructor with the C++11 feature: `using systemCall::systemCall`.