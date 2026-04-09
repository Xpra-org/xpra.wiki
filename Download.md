![Download](https://xpra.org/icons/download.png)

Download shortcuts:

[![MS Windows](https://xpra.org/icons/win32.png)](#-microsoft-windows)
[![MacOS](https://xpra.org/icons/osx.png)](#-macos)
[![RPM](https://xpra.org/icons/rpm.png)](#-for-rpm-distributions)
[![Debian](https://xpra.org/icons/debian.png)](#-for-debian-based-distributions)

<p></p>
&nbsp;
<p></p>

---


Downloads are listed here for all the [supported platforms](./Platforms).\
For most use cases, you can install [any supported version](./Versions) on both client and server.

## Download Channels
There are 3 separate repositories which you can browse, each tracking a different version:
* [`LTS`](https://xpra.org/lts) contains the [v5.1.x](https://github.com/Xpra-org/xpra/tree/v5.1.x) Long Term Support releases
* [`stable`](https://xpra.org/stable) is currently tracking the latest branch from the v6.x series
* [`beta`](https://xpra.org/beta) is the most up-to-date channel

## Source Downloads
The source can be downloaded directly from https://github.com/Xpra-org/xpra, or using release snapshots:
* [pypi releases](https://pypi.org/project/xpra/#history) (preferred)
* [xpra.org](https://xpra.org/src/) (identical to pypi)
* [github releases](https://github.com/Xpra-org/xpra/releases) (use as backup solution only)

## ![Signatures](https://xpra.org/icons/authentication.png) Signatures
All the binary downloads are signed using the PGP key https://xpra.org/xpra.asc aka `F18AD6BB`, the key fingerprint is `B499 3B57 3231 48E3 7977  E5D8 7325 4CAD 1797 8FAF`.\
For rather [tedious reasons](https://github.com/Xpra-org/xpra/issues/3446), you may need to import two almost identical versions of this key to use the repositories on Debian systems.

## Build Types
MS Windows and MacOS builds are binary bundles containing dozens of libraries,
as a result they come in two variants:
|Build Type|Differentiation|
|----------|---------------|
|`Light`   |Low disk space usage, more limited codec support|
|`Full`    |Complete installation with all codecs, including server support - much bigger|

***

# ![MS Windows](https://xpra.org/icons/win32.png) Microsoft Windows

<details>
  <summary>References</summary>

### Installation Formats
The Microsoft Windows download directories ([LTS](https://xpra.org/lts/MSWindows/), [stable](https://xpra.org/stable/windows/) and [beta](https://xpra.org/beta/MSWindows/)) contain for each architecture:
|Format|Purpose|
|------|-------|
|`EXE`|General purpose installer|
|`MSI`|alternative installer for unattended installations|
|`ZIP`|local installation without administrative rights, missing file association|

### Architectures
Both `x86_64` (aka `AMD64` or `x64`) and `arm64` are fully supported, but `arm64` builds has more limited hardware support.

### Signature and SBOM
* ![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true) the signatures can be verified using `GPG`, see details above
* ![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true) the sbom files uses the [cyclonedx](https://cyclonedx.org/) JSON file format, these files may be slightly incomplete for non-Light builds

### Unattended installations
* use the `MSI` installer
* use the `EXE` installer with the `/verysilent` [InnoSetup command line argument](https://jrsoftware.org/ishelp/index.php?topic=setupcmdline)

</details>

<details>
  <summary>Download Links</summary>

## Light builds

|Architecture|Channel|EXE Download|MSI Download|ZIP Download|SBOM|
|------------|-------|------------|------------|------------|----|
|`x86_64`|LTS|[Xpra-Light_Setup.exe](https://xpra.org/lts/windows/Xpra-Light_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/windows/Xpra-Light_Setup.exe.gpg) |[Xpra-Light.MSI](https://xpra.org/lts/windows/Xpra-Light.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/windows/Xpra-Light.msi.gpg) |[Xpra-Light.zip](https://xpra.org/lts/windows/Xpra-Light.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/windows/Xpra-Light.zip.gpg) |[![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/lts/windows/Xpra-Light.json)|
|`arm64`|LTS|[Xpra-Light_Setup.exe](https://xpra.org/lts/MSWindows/arm64/Xpra-Light_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MSWindows/arm64/Xpra-Light_Setup.exe.gpg) |[Xpra-Light.MSI](https://xpra.org/lts/MSWindows/arm64/Xpra-Light.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MSWindows/arm64/Xpra-Light.msi.gpg) |[Xpra-Light.zip](https://xpra.org/lts/MSWindows/arm64/Xpra-Light.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MSWindows/arm64/Xpra-Light.zip.gpg) |[![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/lts/MSWindows/arm64/Xpra-Light.json)|
|`x86_64`|stable|[Xpra-Light_Setup.exe](https://xpra.org/stable/windows/Xpra-Light_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/windows/Xpra-Light_Setup.exe.gpg) |[Xpra-Light.MSI](https://xpra.org/stable/windows/Xpra-Light.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/windows/Xpra-Light.msi.gpg) |[Xpra-Light.zip](https://xpra.org/stable/windows/Xpra-Light.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/windows/Xpra-Light.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/stable/windows/Xpra-Light.json)|
|`arm64`|stable|[Xpra-Light_Setup.exe](https://xpra.org/stable/MSWindows/arm64/Xpra-Light_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MSWindows/arm64/Xpra-Light_Setup.exe.gpg) |[Xpra-Light.MSI](https://xpra.org/stable/MSWindows/arm64/Xpra-Light.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MSWindows/arm64/Xpra-Light.msi.gpg) |[Xpra-Light.zip](https://xpra.org/stable/MSWindows/arm64/Xpra-Light.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MSWindows/arm64/Xpra-Light.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/stable/MSWindows/arm64/Xpra-Light.json)|
|`x86_64`|beta|[Xpra-Light_Setup.exe](https://xpra.org/beta/windows/Xpra-Light_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/windows/Xpra-Light_Setup.exe.gpg) |[Xpra-Light.MSI](https://xpra.org/beta/windows/Xpra-Light.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/windows/Xpra-Light.msi.gpg) |[Xpra-Light.zip](https://xpra.org/beta/windows/Xpra-Light.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/windows/Xpra-Light.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/beta/windows/Xpra-Light.json)|
|`arm64`|beta|[Xpra-Light_Setup.exe](https://xpra.org/beta/MSWindows/arm64/Xpra-Light_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MSWindows/arm64/Xpra-Light_Setup.exe.gpg) |[Xpra-Light.MSI](https://xpra.org/beta/MSWindows/arm64/Xpra-Light.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MSWindows/arm64/Xpra-Light.msi.gpg) |[Xpra-Light.zip](https://xpra.org/beta/MSWindows/arm64/Xpra-Light.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MSWindows/arm64/Xpra-Light.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/beta/MSWindows/arm64/Xpra-Light.json)|


## Full builds
|Channel|EXE Download|MSI Download|ZIP Download|SBOM|
|-------|------------|------------|------------|----|
|LTS|[Xpra_Setup.exe](https://xpra.org/lts/windows/Xpra_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/windows/Xpra_Setup.exe.gpg) |[Xpra.MSI](https://xpra.org/lts/windows/Xpra.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/windows/Xpra.msi.gpg) |[Xpra.zip](https://xpra.org/lts/windows/Xpra.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/windows/Xpra.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/lts/windows/Xpra.json)|
|stable|[Xpra_Setup.exe](https://xpra.org/stable/windows/Xpra_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/windows/Xpra_Setup.exe.gpg) |[Xpra.MSI](https://xpra.org/stable/windows/Xpra.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/windows/Xpra.msi.gpg) |[Xpra.zip](https://xpra.org/stable/windows/Xpra.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/windows/Xpra.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/stable/windows/Xpra.json)|
|beta|[Xpra_Setup.exe](https://xpra.org/beta/windows/Xpra_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/windows/Xpra_Setup.exe.gpg) |[Xpra.MSI](https://xpra.org/beta/windows/Xpra.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/windows/Xpra.msi.gpg) |[Xpra.zip](https://xpra.org/beta/windows/Xpra.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/windows/Xpra.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/beta/windows/Xpra.json)|


## Alternatives
* you can also install xpra using [MSYS2](http://www.msys2.org/) by running `pacman -S mingw-w64-x86_64-python3-xpra`. There are downsides to this installation method: no nvidia codecs or file association. You can control some of the components and dependencies manually, though this is not easy
* [build from source](https://github.com/Xpra-org/xpra/blob/master/docs/Build/MSWindows.md)
* [html5 client](https://github.com/Xpra-org/xpra-html5)
</details>

***

# ![MacOS](https://xpra.org/icons/osx.png) MacOS
<details>
  <summary>Download Formats</summary>

The macOS download directories ([LTS](https://xpra.org/lts/MacOS/), [stable](https://xpra.org/dists/MacOS/) and [beta](https://xpra.org/beta/MacOS/)) contain:

|Format|Purpose|
|------|-------|
|`PKG`|Structured package format: preferred, will install file association|
|`DMG`|Disk Image: general purpose installer|
</details>

<details>
  <summary>Download Links</summary>

The latest builds for each MacOS download channel ([LTS](https://xpra.org/lts/MacOS/), [stable](https://xpra.org/stable/MacOS/) and [beta](https://xpra.org/beta/MacOS/)) are:
## Light builds
(only available with the `arm64` beta channel for now)
|Architecture|Format|LTS Download|Stable Download|Beta Download|
|:-----------|:-----|---------------------------:|--------------:|------------:|
|arm64|`DMG`| n/a | n/a |[Xpra-Light.dmg](https://xpra.org/beta/MacOS/arm64/Xpra-Light.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MacOS/arm64/Xpra-Light.dmg.gpg)|
|arm64|`PKG`| n/a | n/a |[Xpra-Light.pkg](https://xpra.org/beta/MacOS/arm64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MacOS/arm64/Xpra-Light.pkg.gpg)|


## Full builds
|Architecture|Format|LTS Download|Stable Download|Beta Download|
|:-----------|:-----|---------------------------:|--------------:|------------:|
|x86_64|`DMG`|[Xpra.dmg](https://xpra.org/lts/MacOS/x86_64/Xpra.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MacOS/x86_64/Xpra.dmg.gpg)|[Xpra.dmg](https://xpra.org/stable/MacOS/x86_64/Xpra.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MacOS/x86_64/Xpra.dmg.gpg)|[Xpra.dmg](https://xpra.org/beta/MacOS/x86_64/Xpra.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MacOS/x86_64/Xpra.dmg.gpg)|
|x86_64|`PKG`|[Xpra.pkg](https://xpra.org/lts/MacOS/x86_64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MacOS/x86_64/Xpra.pkg.gpg)|[Xpra.pkg](https://xpra.org/stable/MacOS/x86_64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MacOS/x86_64/Xpra.pkg.gpg)|[Xpra.pkg](https://xpra.org/beta/MacOS/x86_64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MacOS/x86_64/Xpra.pkg.gpg)|
|||||
|arm64|`DMG`|[Xpra.dmg](https://xpra.org/lts/MacOS/arm64/Xpra.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MacOS/arm64/Xpra.dmg.gpg)|[Xpra.dmg](https://xpra.org/stable/MacOS/arm64/Xpra.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MacOS/arm64/Xpra.dmg.gpg)|[Xpra.dmg](https://xpra.org/beta/MacOS/arm64/Xpra.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MacOS/arm64/Xpra.dmg.gpg)|
|arm64|`PKG`|[Xpra.pkg](https://xpra.org/lts/MacOS/arm64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MacOS/arm64/Xpra.pkg.gpg)|[Xpra.pkg](https://xpra.org/stable/MacOS/arm64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MacOS/arm64/Xpra.pkg.gpg)|[Xpra.pkg](https://xpra.org/beta/MacOS/arm64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MacOS/arm64/Xpra.pkg.gpg)|
</details>

These MacOS packages are *not notarized*, please see [Can't you just right click?](https://lapcatsoftware.com/articles/unsigned.html) for installation.

🔴 If MacOS complains that the application is damaged, run:\
`sudo xattr -rd com.apple.quarantine /Applications/Xpra.app`

***

# ![Linux](https://xpra.org/icons/linux.png) Linux

Automated repository installation for supported distributions (Fedora, RHEL and clones, Debian and Ubuntu) using a shell script:
```shell
curl https://xpra.org/get-xpra.sh | bash
```

---

Or as separate steps:
```shell
git clone https://github.com/Xpra-org/xpra
cd xpra
./setup.py install-repo
```
Then you can just install `xpra` using your package manager.  
To install the `beta` or `lts` channels, use the `install-beta-repo` or `install-lts-repo` subcommands instead.

## Sub-packages

Starting with version 6, xpra packages make extensive use of [sub-packages](https://github.com/Xpra-org/xpra/blob/master/docs/Build/Packaging.md).

As long as you avoid [buggy downstream packages](https://github.com/Xpra-org/xpra/wiki/Distribution-Packages), installing `xpra` using your package manager should install the client and server components as well as most picture codecs and audio support.  


## ![RPM](https://xpra.org/icons/rpm.png) for RPM distributions:

<details>
  <summary>Download Links</summary>

* download the chosen repository file (`stable`, `lts` or `beta`) into `/etc/yum.repos.d` as root, ie: for
Fedora:
```shell
# also available:
# REPO="xpra-lts"
# REPO="xpra-beta"
REPO="xpra"
wget -O /etc/yum.repos.d/xpra.repo https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/Fedora/${REPO}.repo
```
* `dnf install xpra`

|Distribution|LTS Repository file|Stable Repository file|Beta Repository File|Extra Notes|
|------------|-------------------|----------------------|--------------------|-----------|
|[Fedora](https://getfedora.org/)|[xpra-lts.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/Fedora/xpra-lts.repo)|[xpra.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/Fedora/xpra.repo)|[xpra-beta.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/Fedora/xpra-beta.repo)|
|[AlmaLinux](https://almalinux.org/)|[xpra-lts.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/almalinux/xpra-lts.repo)|[xpra.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/almalinux/xpra.repo)|[xpra-beta.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/almalinux/xpra-beta.repo)|enable `crb` and `EPEL`|
|[RockyLinux](https://rockylinux.org/)|[xpra-lts.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/rockylinux/xpra-lts.repo)|[xpra.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/rockylinux/xpra.repo)|[xpra-beta.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/rockylinux/xpra-beta.repo)| enable `crb` and `EPEL`|
|[OracleLinux](https://www.oracle.com/linux/)|[xpra-lts.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/oraclelinux/xpra-lts.repo)|[xpra.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/oraclelinux/xpra.repo)|[xpra-beta.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/oraclelinux/xpra-beta.repo)| enable `codeready_builder` and `EPEL`|
|[RedHat Enterprise Linux](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux)| use AlmaLinux repository | use AlmaLinux repository |
|[CentOS](https://www.centos.org/)| use AlmaLinux repository | use AlmaLinux repository |
|[CentOS Stream](https://www.centos.org/)|[xpra-lts.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/CentOS-Stream/xpra-lts.repo)|[xpra.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/CentOS-Stream/xpra.repo)|[xpra-beta.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/CentOS-Stream/xpra-beta.repo)|


Starting with version 5, the RPM packages depend on [rpmfusion](https://rpmfusion.org/) packages for some codecs, RHEL and clones also depend on [EPEL](https://docs.fedoraproject.org/en-US/epel/) packages.  
To enable `crb`: `dnf config-manager --set-enabled crb`  
Should you wish to do so, you can also [build your own packages](./Building-RPM).  
Unreleased distributions (ie: `Fedora Rawhide`) should use the beta repositories, your mileage may vary.
</details>


## ![Debian](https://xpra.org/icons/debian.png) for Debian based distributions:
<details>
  <summary>Download Links</summary>

* ensure the SSL certificates are up to date:
  `sudo apt install ca-certificates`
* import the key used for signing the packages (newer Debian releases require a newer key, a newer sources format, etc):
  ```shell
  sudo wget -O "/usr/share/keyrings/xpra.asc" https://xpra.org/xpra.asc
  ```
  (if the file already exists, you may [hit some problems](https://github.com/orgs/Xpra-org/discussions/3960#discussioncomment-6703203) )
* download the appropriate repository file (see table below) into `/etc/apt/sources.list.d` as root:\
  `cd /etc/apt/sources.list.d ; wget $REPOFILE`
* then run `apt update ; apt install xpra`

|Distribution|LTS Repository File|Stable Repository File|Beta Repository File|
|:-----------|:------------------|:---------------------|:-------------------|
|[Debian Bullseye](https://wiki.debian.org/DebianBullseye)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/bullseye/xpra-lts.sources)|not available|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/bullseye/xpra-beta.sources)|
|[Debian Bookworm](https://www.debian.org/releases/bookworm/)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/bookworm/xpra-lts.sources)|[xpra.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/bookworm/xpra.sources)|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/bookworm/xpra-beta.sources)|
|[Debian Trixie](https://wiki.debian.org/DebianTrixie)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/trixie/xpra-lts.sources)|[xpra.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/trixie/xpra.sources)|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/trixie/xpra-beta.sources)|
|[Debian Forky](https://wiki.debian.org/DebianForky)|_(*)_ use beta only|_(*)_ use beta only|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/forky/xpra-beta.sources)|
|[Debian Sid](https://www.debian.org/releases/sid/)|_(*)_ use beta only|_(*)_ use beta only|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/sid/xpra-beta.sources)|
|[Ubuntu Bionic Beaver](https://wiki.ubuntu.com/BionicBeaver)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/bionic/xpra-lts.sources)|_(*)_ not available|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/bionic/xpra-beta.sources)|
|[Ubuntu Focal Fossa](https://wiki.ubuntu.com/FocalFossa)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/focal/xpra-lts.sources)|_(*)_ not available|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/focal/xpra-beta.sources)|
|[Ubuntu Jammy Jellyfish](https://releases.ubuntu.com/22.04/)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/jammy/xpra-lts.sources)|[xpra.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/jammy/xpra.sources)|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/jammy/xpra-beta.sources)|
|[Ubuntu Noble Nombat](https://launchpad.net/ubuntu/noble)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/noble/xpra-lts.sources)|[xpra.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/noble/xpra.sources)|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/noble/xpra-beta.sources)|
|[Ubuntu Plucky Puffin](https://launchpad.net/ubuntu/plucky)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/plucky/xpra-lts.sources)|[xpra.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/plucky/xpra.sources)|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/plucky/xpra-beta.sources)|
|[Ubuntu Resolute Raccoon](https://launchpad.net/ubuntu/resolute)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/resolute/xpra-lts.sources)|[xpra.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/resolute/xpra.sources)|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/resolute/xpra-beta.sources)|



The DEB repositories may require the "universe" repository source to be activated to get all the features.  
_(*)_ Distributions that do not provide a stable ABI should enable the beta repository.  
_(*)_ Older distributions can only run xpra 5.x and not later versions.
</details>

***

<details>
  <summary>Step by step example for installing the stable repository on Ubuntu Noble Numbat</summary>

Execute these commands as `root` (ie: using `sudo):
```shell
DISTRO="noble"
# other options:
# REPO="xpra-lts"
# REPO="xpra-beta"
REPO="xpra"
# install https support for apt (which may be installed already):
apt update
apt install apt-transport-https software-properties-common
apt install ca-certificates
# add xpra GPG key:
wget -O "/usr/share/keyrings/xpra.asc" https://xpra.org/xpra.asc
# add the xpra repository:
wget -O "/etc/apt/sources.list.d/$REPO.sources" https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/$DISTRO/$REPO.sources
# install the xpra package:
apt update
apt install xpra
```
For other distributions or variants, simply change `DISTRO` to match your distribution name.
</details>
