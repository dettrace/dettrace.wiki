What kind of overheads can we expect from ptrace under different scenarios? Specifically for builds
using dpkg-buildpackage?

## Strace System Call frequency:
First we use strace with -c for print statistics, this produces this table of results (sorted by system call frequency):

```
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
  0.50    0.322421           3     98590     12747 lstat
  0.46    0.293982           4     83894     49576 openat
  0.13    0.081134           1     72653         2 rt_sigaction
  0.47    0.304283           5     62285           read
  0.23    0.149341           3     58514      4052 close
  0.22    0.139126           2     56447     38799 stat
  0.17    0.109455           2     44198           rt_sigprocmask
  0.22    0.142897           3     44141       494 lseek
  0.19    0.120007           3     38294           mmap
  0.12    0.079212           2     33307           fstat
  0.17    0.111846           4     26792           mprotect
  0.10    0.066205           3     23545     18386 access
  0.19    0.119298           7     18127         2 msgrcv
  0.17    0.108304           6     18125           msgsnd
  0.12    0.076276           4     17930           write
  0.07    0.047677           3     17413         1 semop
  0.07    0.044014           3     15414           brk
  0.03    0.022187           2     13933           getpid
  0.05    0.031987           3      9587        35 fcntl
 95.83   61.772866        7150      8640      3448 wait4
  0.01    0.009226           2      6004           dup2
  0.02    0.015038           3      5978      3175 ioctl
  0.03    0.016959           3      5004           clone
  0.02    0.009936           2      4095           geteuid
  0.01    0.009596           2      4025           getegid
  0.01    0.009575           2      4024           getuid
  0.01    0.009601           2      4022           getgid
  0.02    0.014476           4      3783         6 rt_sigreturn
  0.01    0.009514           3      3699       899 execve
  0.06    0.037849          11      3466           munmap
  0.01    0.005929           2      2800           arch_prctl
  0.01    0.006983           3      2629           prlimit64
  0.02    0.014540           6      2439      2260 statfs
  0.02    0.014005           6      2412           pipe
  0.02    0.012422           6      1949           getdents
  0.01    0.006674           4      1756       408 newfstatat
  0.01    0.003427           2      1530           set_robust_list
  0.01    0.003468           3      1325           set_tid_address
  0.01    0.004299           4      1107           dup
  0.02    0.009927          13       775       298 unlinkat
  0.00    0.002069           3       758           msgget
  0.00    0.002505           4       618           readlink
  0.00    0.001653           3       491           sysinfo
  0.00    0.002370           5       473           pread64
  0.00    0.000752           2       399           umask
  0.00    0.000917           2       397        77 fadvise64
  0.01    0.006891          18       389           unlink
  0.10    0.063638         170       375        10 futex
  0.00    0.001031           3       374           semget
  0.00    0.000990           3       296           getcwd
  0.00    0.000735           3       276           chdir
  0.00    0.000524           2       214           uname
  0.00    0.000612           3       211           getppid
  0.00    0.000466           2       205         6 faccessat
  0.00    0.001067           5       200           vfork
  0.00    0.000460           3       160           getpgrp
  0.00    0.000716           5       147           chmod
  0.00    0.001676          11       146        62 mkdir
  0.00    0.000392           4       105           fchmodat
  0.00    0.000399           4       100           getrusage
  0.00    0.002927          36        82           rename
  0.00    0.000421           7        61           splice
  0.00    0.000272           5        56        56 fchownat
  0.00    0.000271           5        52        11 fstatfs
  0.00    0.000162           3        49           fchdir
  0.00    0.000084           2        47           poll
  0.00    0.000199           5        40           utimensat
  0.00    0.000127           4        36           socket
  0.00    0.000153           4        36        36 connect
  0.00    0.000201           6        36           fchmod
  0.00    0.000139           5        30           flistxattr
  0.00    0.000123           4        29        29 lchown
  0.00    0.000053           3        20           getgroups
  0.00    0.000174          10        18           symlinkat
  0.00    0.000015           1        14           sched_getaffinity
  0.00    0.000145          13        11           rmdir
  0.00    0.000043           4        11           utimes
  0.00    0.000059           6        10           madvise
  0.00    0.000059           7         8           llistxattr
  0.00    0.000000           0         7         7 fchown
  0.00    0.000009           1         7           sigaltstack
  0.00    0.000118          20         6           symlink
  0.00    0.000000           0         6           prctl
  0.00    0.000036           6         6           readlinkat
  0.00    0.000511         102         5           fsync
  0.00    0.000207          41         5           creat
  0.00    0.000026           7         4           semctl
  0.00    0.000036           9         4           msgctl
  0.00    0.000034           9         4           chown
  0.00    0.000000           0         4         2 seccomp
  0.00    0.000018           6         3           select
  0.00    0.000024          12         2           kill
  0.00    0.000116          58         2           setsid
  0.00    0.000015          15         1           mremap
  0.00    0.000000           0         1           nanosleep
  0.00    0.000008           8         1           dup3        
```

We will pick the 20 most popular system calls and use those to gather overhead cost for "top 20" vs. "least 20".

Most called: lstat, openat, rt_sigaction, read, close, stat, rt_sigprocmask, lseek, mmap, fstat, mprotect, access, msgrcv, msgsnd, write, semop, brk, getpid, fcntl, wait4.

Least called: dup3, nanosleep, mremap, setsid, kill, select, seccomp, chown, msgctl, semctl, creat, fsync, readlinkat, prctl, syslink, sigaltstack, fchown, llistxattr, madvise, rmdir.

## Results
Build xdelta package on Ubuntu 18.04 using dpkg-buildpackage. Averaged from 3 executions, unless stated otherwise, each test was performed using a Rust stracer which does no work to enforce determinism. It merely creates a coroutine, which gets the registers, and logs the name of system call, it then skips the post hook.

```
|--------------------+----------+------------+-------------+------------|
| Test Type          | User (s) | System (s) | Elapsed (s) | % Overhead |
|--------------------+----------+------------+-------------+------------|
| Baseline           |    18.17 |       5.13 |       22.97 | 0 %        |
| Pre & Post, -O0    |    61.67 |      19.79 |       74.58 | 224.68 %   |
| Pre & Post         |    25.52 |      22.35 |       44.34 | 93.04 %    |
| Pre Only           |    23.17 |      15.50 |       36.27 | 57.90 %    |
| None Intercepted   |    19.39 |       6.39 |       24.99 | 8.79 %     |
| Least 20 syscalls  |    19.30 |       6.47 |       25.18 | 9.62 %     |
| Top 20 sycalls     |    22.63 |      14.98 |       35.60 | 54.98 %    |
| Pre, No Coroutines |    21.47 |      15.19 |       34.35 | 49.54 %    |
|--------------------+----------+------------+-------------+------------|
```
(Percentage Overhead based on elapsed time)

The test types are described here:
**baseline**: Native execution with no tracing at all.
**Pre & Post, -O0**: Intercept all system calls once for pre-hook and once for post hook, this represents, a ptrace implementation as "if there was no seccomp". We do not optimize compilation to see if it makes a difference in execution time?
**Pre & Post**: Same as above, we compile with -O3
**Pre Only**: Only intercept on the pre hooks for all system calls.
**None Intercepted**: No system call (except for fork, clone, vfork, and execve, which are necessary for proper tracing) are intercepted, represents a best case scenario since we still have the overhead of running under ptrace and seccomp.
**least 20 syscalls**: Intercept the least called 20 system calls according to our strace statistics gathering program on the same program.
**top 20 syscalls**: Same as above but use the 20 most frequently called.
**Pre, No Coroutines**: Intercept only pre hooks for all system calls, do not create a minimal coroutine, this tests the overhead of our coroutines logging and getting registers.

## Discussion
In general it seems our intuition is right, the cost of the system call is both affected by the number of system calls we intercept, how frequently these system calls are intercepted, and how much work must be done on our end.

So if we are able to cut the number of context switches and/or the amount of work that must be done, we should see improvements.

I found a few things interesting:
- Most surprising was the difference between Pre & Post, (-O0) vs Pre & Post (-03). The only difference is the optimization level used (of course this assumes intercepting everything, and post hooks, so it's a worse case) but the relative speed of the language does make a difference, similarly, it seems the amount of computation we do will also make a difference. Specially for system calls called most often.
- Pre & Post vs Pre Only, this gives us a straightforward measurement of the cost of the context switches, since we intercept exactly twice as many events in Pre & Post vs just Pre.
- Top vs Least: Not all system calls are created equal, putting in work to the most called system calls will pay off, we should also not worry about system calls that are intercepted only a few times.