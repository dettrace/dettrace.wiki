## What's This?
This page will show you how to create your own chroots, install them, chroot into them, and install packages.
Then, using `detTrace`, build packages. As of now, detTrace only supports Debian Wheezy, as newer versions of `dpkg-buildpackage` use threads and some system calls which we do not yet support (work in progress).

## Installing Chroot
The command `debboostrap` can install Wheezy chroots into your _cwd_:
```bash
$> sudo debootstrap wheezy wheezy
```
This will install a brand new chroot named `wheezy/`. Aside: unfortunately "chroot" is both used to describe the action of changing the root directory of a process, and the "file tree image" which contains all the files needed for an "operating system".

Sudo is necessary for several Debian commands, if I include sudo in the command, it is needed...

Once the wheezy image is installed, you will notice it looks like a root of a Linux system:
```bash
$> ls wheezy/
bin/   dev/  home/  lib64/  mnt/  proc/  run/   selinux/  sys/  usr/
boot/  etc/  lib/   media/  opt/  root/  sbin/  srv/      tmp/  var/
```

Since we used sudo, the entire folder is own by `root`. While detTrace does not require root privileged, if the files/directory are owned by root, we will get a `permission denied` error from detTrace.

The simplest solution is to change the owner to you:
```bash
sudo chown -R your_username:your_groupname wheezy/
sudo chown -R `whoami`:`whoami` wheezy/ # shortcut for above if there's a group named after you
```

If you are unpacking a pre-existing chroot filesystem tarball, it must also be done via `sudo`. Failing to do so leads to obscure issues later on with, e.g., `apt-get update` hanging if pointed at an internet-based mirror. I think the root cause (pun intended!) is that `tar` needs sudo permissions to create certain special device-like files (at least, without sudo, `tar` issues some warnings along these lines), and if these are missing then the system doesn't work quite right.

Now, it is possible to `chroot` into your Wheezy chroot, using the chroot command ;)
For example:
```bash
$> sudo chroot wheezy/
$> # Commands are now inside chroot!
```
**But do not do it this way**! Instead, we should `chroot` using the following command, setting the LC_ALL env-variable to avoid locale warnings:
```bash
$> LC_ALL=C sudo unshare -m chroot wheezy bash
$> # You're now inside the chroot with a new mount namespace
```

We need to set up some mounts and special files the OS needs, however to avoid affecting the mounts in the host OS, we will create a new mount namespace:
```bash
$> # This is inside the chroot after using the unshare command above.
$> mount proc /proc -t proc
$> mount devpts /dev/pts -t devpts
```
If you ls `/proc` you will see we're still sharing the pid namespace with the host OS but that's okay.

You can be sure you're not polluting the global namespace by checking your `/etc/mtab` file. At the bottom you should *not* see your mount listed (assuming you did it right). Try doing it without the `unshare` and you will notice an entry at the bottom of the file, you can always unmount manually: `umount /pathToWheezy/wheezy/etc` (same for `/dev/pts/`).

Using the command sequence above to go back into the chroot (if you exit the chroot, you need all the commands, including the mounts).

## Setting up Wheezy Chroot for package installation.
The next interesting file is the `/etc/apt/sources.list`, currently it only contains one line `deb https://deb.debian.org/debian wheezy main` this is enough to download packages from the apt repo, but we also want to download source. (Note: you may need to install certificates via apt-get to enable https.) So we add an entry to this file:
```bash
# May or may not be needed
$> apt-get install apt-transport-https ca-certificates
# Definitely do it
$> echo "deb-src https://deb.debian.org/debian wheezy main" >> /etc/apt/sources.list
$> apt-get update
$> apt-get install dpkg-dev # You will need this!
```

> **Update from 5 April 2019** The main debian package mirror seems to have deprecated wheezy packages. Joe got builds to work by changing the contents of `/etc/apt/sources.list` to point to the Debian archive mirror instead:
```
$> cat /etc/apt/sources.list
deb http://archive.debian.org/debian-archive/debian wheezy main
deb-src http://archive.debian.org/debian-archive/debian wheezy main
```

Now you should be able to download the source code for a package:
```bash
$> cd /home/
$> ls
$> mkdir sl
$> cd sl/
$> apt-get source sl
$> ls
sl-3.03  sl_3.03-17.debian.tar.gz  sl_3.03-17.dsc  sl_3.03.orig.tar.gz
```

Here you must also install the dependencies needed by the package and untar the files:
```bash
$> apt-get -y build-dep sl
$> dpkg-source -x *.dsc build
```

You could install it this package now from `sl/build/` by doing `dpkg-buildpackage -us -uc -b`. I get this annoying warning from perl:
```
perl: warning: Please check that your locale settings:
	LANGUAGE = (unset),
	LC_ALL = (unset),
	LC_PAPER = "en_US.UTF-8",
	LC_ADDRESS = "en_US.UTF-8",
	LC_MONETARY = "en_US.UTF-8",
	LC_NUMERIC = "en_US.UTF-8",
	LC_TELEPHONE = "en_US.UTF-8",
	LC_IDENTIFICATION = "en_US.UTF-8",
	LC_MEASUREMENT = "en_US.UTF-8",
	LC_TIME = "en_US.UTF-8",
	LC_NAME = "en_US.UTF-8",
	LANG = "en_US.UTF-8"
```
So I prepend `LC_ALL=C dpkg-buildpackage -us -uc -b` and this runs all the way. (**Or** if you called `unshare` with `LC_ALL=C` as shown above, you shouldn't see this Perl Warning or need to prepend anything to `dpkg-buildpackge`).

To install your newly built package you should use `dpkg -i`. First, you'll need to change the owner of `/var/cache/man` back to `man`, of course.

```bash
$> chown -R man /var/cache/man
$> dpkg -i *.deb
```

## Building package from DetTrace
Exiting the chroot. We can use this chroot to build packages from detTrace as well. The one caveat is that detTrace doesn't need sudo, but after the actions above, some of the files are owned by root. So that detTrace has read/write permissions to all directories and files, we must again run the chown command above.

After that is done, you can build from detTrace as so:
```bash
./bin/dettrace --chroot wheezy/ --working-dir ./wheezy/home/sl/build/ dpkg-buildpackage -uc -us -b
```
Where `--chroot wheezy` is the path to your Wheezy image, `--working-dir` points to the build directory inside of the chroot image where the source of `sl` is. Notice this is running outside the Wheezy image but internally chrooting into the Wheezy image. Also note the `LC_ALL=C` env var is not needed for some reason...

Some builds, such as `clang` may need the `--convert-uids` flag to build succesfully.