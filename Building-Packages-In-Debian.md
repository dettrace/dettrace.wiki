## Apt

[From Apt Wikipedia](https://en.wikipedia.org/wiki/APT_(Debian))

_apt_ is a front end to _dpkg_:
> While dpkg performs actions on individual packages, apt tools manage relations (especially dependencies) between them, as well as sourcing and management of higher-level versioning decisions (release tracking and version pinning).

_apt_ uses location configuration file `/etc/apt/sources.list` to locate the desired packages, which might be available on the network or a removable storage medium.

### Files related to apt:
- `/etc/apt/sources.list` Locations to fetch packages from.
- `/etc/apt/sources.list.d/` Additional source list fragments.
- `/etc/apt/apt.conf` _apt_ configuration file.
- `/etc/apt/apt.conf.d/` _apt_ configuration file fragments.
- `/etc/apt/preferences` version preferences file. This is where you would specify "pinning", i.e. a preference to get certain packages from a separate source or from a different version of a distribution.
- `/var/cache/apt/archives/` storage area for retrieved package files.
- `/var/cache/apt/archives/partial/`: storage area for package files in transit.
- `/var/lib/apt/lists/` storage area for state information for each package resource specified in sources.list
- `/var/lib/apt/lists/partial/` storage area for state information in transit.

## dpkg
_dpkg_ is used to install, remove, and provide information about .deb packages. _dpkg_ (Debian Package) itself is a low level tool. _apt_ (Advanced Packaging Tool), a higher level tool, is more commonly used than _dpkg_ as it can fetch packages from remote locations and deal with complex package relations, such as dependency resolution.
### dpkg-source
Debian source package (.dsc) manipulation tool. packs and unpacks Debian source archives (*.dsc files). A command like `dpkg-source -x "sl_3.03-17build1.dsc" build`, extracts the `sl` source files into build:
```bash
    dettrace-experiments ) ls build
    debian/  header.h  Makefile  sl.c  sl.h  sl-h.c  sl-h.h  sl.txt
    dettrace-experiments ) ls build/debian/
    changelog  copyright  man/      README.Debian   README.source  source/
    compat     dirs       patches/  README.jp       rules*
    control    docs       README    README.sl-h.jp  sl.install
```
### dpkg-deb
Debian package archive (.deb) manipulation tool.

### dpkg-buildpackage
Build binary or source packages from sources. This is what is actually building the package. See the man page for all details. In general this is what it does (from `man 1 dpkg-buildpackage`). _dpkg-buildpackage_  is  a  program  that  automates  the  process of building a Debian package. It consists of the following steps:

1) It prepares the build environment by setting various  environment  variables  (see `ENVIRONMENT`),  runs the init hook, and calls `dpkg-source --before-build` (unless `-T` or `--target` has been used).
2) It checks that the build-dependencies and build-conflicts are satisfied (unless `-d` or `--no-check-builddeps` is specified).
3) If one or more specific targets have been selected with the `-T` or `--target option`, it calls those targets and stops here. Otherwise it runs  the  preclean  hook  and calls `fakeroot` debian/rules  clean  to  clean  the  build-tree  (unless  `-nc`  or `--no-pre-clean` is specified).
4) It runs the source hook and calls `dpkg-source -b` to generate  the  source  package (if a source build has been requested with `--build` or equivalent options).
5) It  runs  the build hook and calls debian/rules build-target, then runs the binary hook followed by `fakeroot` debian/rules binary-target (unless a  source-only  build has  been  requested with `--build=source` or equivalent options).  Note that build-target and binary-target are either build and binary (default case, or if  an  any and  all  build  has  been  requested  with  `--build`  or  equivalent  options), or build-arch and binary-arch (if an any and not all build has  been  requested  with `--build` or equivalent options), or build-indep and binary-indep (if an all and not any build has been requested with` --build` or equivalent options).
6. Unless a source-only build has been requested, it  runs  the  buildinfo  hook  and calls  `dpkg-genbuildinfo` to generate a _.buildinfo_ file.  Several `dpkg-buildpackage` options are forwarded to `dpkg-genbuildinfo`.
7. It runs the changes hook and calls `dpkg-genchanges` to generate  a  _.changes_  file. The  name  of  the  _.changes_  file will depend on the type of build and will be as specific as necessary but not more; for a build that includes any the name will be _source-name_source-version_arch.changes_,  or  otherwise  for a build that includes all the name will be _source-name_source-version_all.changes_, or  otherwise  for  a build    that    includes    source   the   name   will   be   _source-name_source-version_source.changes_.   Many  `dpkg-buildpackage`   options   are   forwarded   to `dpkg-genchanges`.
8. It  runs  the postclean hook and if `-tc` or` --post-clean` is specified, it will call `fakeroot` debian/rules clean again.
9. It calls `dpkg-source --after-build`.
10. It runs the check hook and calls a package checker for the  _.changes_  file  (if  a command is specified in `DEB_CHECK_COMMAND` or with `--check-command`).
11. It  runs  the  sign hook and calls `gpg2` or `gpg` (as long as it is not an UNRELEASED build, or `--no-sign` is specified) to sign the _.dsc_ file (if  any,  unless  `-us`  or `--unsigned-source`    is    specified),    the   _.buildinfo_   file   (unless   `-ui`, `--unsigned-buildinfo`, `-uc` or `--unsigned-changes` is  specified)  and  the  _.changes_ file (unless `-uc` or `--unsigned-changes` is specified).
12. It runs the done hook.
### Development tools
`dpkg-dev` contains a series of development tools required to unpack, build and upload Debian source packages. These include:
- **dpkg-gencontrol** reads the information from an unpacked Debian tree source and generates a binary package control package, creating an entry for this in Debian/files.
- **dpkg-shlibdeps** calculates the dependencies of runs with respect to libraries.
- **dpkg-genchanges** reads the information from an unpacked Debian tree source that once constructed creates a control file (.changes).
- **dpkg-buildpackage** is a control script that can be used to construct the package automatically.
- **dpkg-distaddfile** adds a file input to debian/files.
- **dpkg-parsechangelog** reads the changes file (changelog) of an unpacked Debian tree source and creates a conveniently prepared output with the information for those changes.

### deb (file format)
Debian packages are standard Unix _ar archives_ that include two tar archives. One archive holds the control information and another contains the installable data. The control archive contents can include the following files:
- `control` contains a brief description of the package as well as other information such as its dependencies.
- `md5sums` contains MD5 checksums of all files in the package in order to detect corrupt or incomplete files.
- `conffiles` lists the files of the package that should be treated as configuration files. Configuration files are not overwritten during an update unless specified.
- `preinst`, `postinst`, `prerm` and `postrm`: are optional scripts that are executed before or after installing or removing the package.
- `config` is an optional script that supports the `debconf` configuration mechanism.
- `shlibs` list of shared library dependencies.

### Reprotest.
Currently running reprotest as `reprotest auto sl_3.03-17build1.dsc`. It seems to call the following as the build command:
```bash
dpkg-source -x "sl_3.03-17build1.dsc" build && # Extract package into build/ directory.
cd build &&
dpkg-buildpackage -uc -us -b' # -uc  (--unsigned-changes) Do not sign the .buildinfo and .changes files
                              # -us, (--unsigned-source) Do not sign the source package
                              # -b, Equivalent to --build=binary or --build=any,all.
                              # build binary or source packages from sources