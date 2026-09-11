# Download Xpra

> Official installers and package repositories for every supported platform and
> release channel.

| Platform | Downloads and installation |
| --- | --- |
| **[Microsoft Windows](#microsoft-windows)** | EXE, MSI, and portable ZIP bundles |
| **[macOS](#macos)** | PKG and DMG bundles for Intel and Apple silicon |
| **[Linux](#linux)** | Automated setup, [RPM repositories](#rpm-distributions), and [Debian repositories](#debian-based-distributions) |

Downloads are available for all [supported platforms](./Platforms). For most
use cases, client and server can run any [supported Xpra version](./Versions).

## Download channels

Three repositories track different release streams:

- [`LTS`](https://xpra.org/lts) contains the [v5.1.x](https://github.com/Xpra-org/xpra/tree/v5.1.x) long-term support releases.
- [`stable`](https://xpra.org/stable) tracks the latest branch from the v6.x series.
- [`beta`](https://xpra.org/beta) contains the newest builds.

See [Build Status](./Build-Status) for availability by distribution,
architecture, and channel.

## Source downloads

Source code is available from the [GitHub repository](https://github.com/Xpra-org/xpra)
and as release snapshots:

- [PyPI releases](https://pypi.org/project/xpra/#history) — preferred
- [xpra.org source archives](https://xpra.org/src/) — identical to PyPI
- [GitHub releases](https://github.com/Xpra-org/xpra/releases) — backup source

## Signatures

All binary downloads are signed with the [Xpra PGP key](https://xpra.org/xpra.asc),
key ID `F18AD6BB`. Its fingerprint is
`B499 3B57 3231 48E3 7977 E5D8 7325 4CAD 1797 8FAF`.

For rather [tedious reasons](https://github.com/Xpra-org/xpra/issues/3446), you may need to import two almost identical versions of this key to use the repositories on Debian systems.

## Build types

Windows and macOS bundles include dozens of libraries and come in two variants:

| Build type | Contents |
| --- | --- |
| **Light** | Lower disk usage with more limited codec support |
| **Full** | All codecs and server support; considerably larger |

## Microsoft Windows

<details>
  <summary>Formats, architectures, signatures, and unattended installation</summary>

### Installation formats
The Microsoft Windows download directories ([LTS](https://xpra.org/lts/MSWindows/), [stable](https://xpra.org/stable/windows/) and [beta](https://xpra.org/beta/MSWindows/)) contain for each architecture:
|Format|Purpose|
|------|-------|
|`EXE`|General purpose installer|
|`MSI`|alternative installer for unattended installations|
|`ZIP`|local installation without administrative rights, missing file association|

### Architectures
Both `x86_64` (aka `AMD64` or `x64`) and `arm64` are fully supported, but `arm64` builds has more limited hardware support.

### Signatures and SBOMs
* ![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true) the signatures can be verified using `GPG`, see details above
* ![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true) the sbom files uses the [cyclonedx](https://cyclonedx.org/) JSON file format, these files may be slightly incomplete for non-Light builds

### Unattended installations
* use the `MSI` installer
* use the `EXE` installer with the `/verysilent` [InnoSetup command line argument](https://jrsoftware.org/ishelp/index.php?topic=setupcmdline)

</details>

<details>
  <summary>Windows download links</summary>

### Light builds

|Architecture|Channel|EXE Download|MSI Download|ZIP Download|SBOM|
|------------|-------|------------|------------|------------|----|
|`x86_64`|LTS|[Xpra-Light_Setup.exe](https://xpra.org/lts/windows/Xpra-Light_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/windows/Xpra-Light_Setup.exe.gpg) |[Xpra-Light.MSI](https://xpra.org/lts/windows/Xpra-Light.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/windows/Xpra-Light.msi.gpg) |[Xpra-Light.zip](https://xpra.org/lts/windows/Xpra-Light.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/windows/Xpra-Light.zip.gpg) |[![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/lts/windows/Xpra-Light.json)|
|`arm64`|LTS|[Xpra-Light_Setup.exe](https://xpra.org/lts/MSWindows/arm64/Xpra-Light_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MSWindows/arm64/Xpra-Light_Setup.exe.gpg) |[Xpra-Light.MSI](https://xpra.org/lts/MSWindows/arm64/Xpra-Light.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MSWindows/arm64/Xpra-Light.msi.gpg) |[Xpra-Light.zip](https://xpra.org/lts/MSWindows/arm64/Xpra-Light.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MSWindows/arm64/Xpra-Light.zip.gpg) |[![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/lts/MSWindows/arm64/Xpra-Light.json)|
|`x86_64`|stable|[Xpra-Light_Setup.exe](https://xpra.org/stable/windows/Xpra-Light_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/windows/Xpra-Light_Setup.exe.gpg) |[Xpra-Light.MSI](https://xpra.org/stable/windows/Xpra-Light.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/windows/Xpra-Light.msi.gpg) |[Xpra-Light.zip](https://xpra.org/stable/windows/Xpra-Light.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/windows/Xpra-Light.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/stable/windows/Xpra-Light.json)|
|`arm64`|stable|[Xpra-Light_Setup.exe](https://xpra.org/stable/MSWindows/arm64/Xpra-Light_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MSWindows/arm64/Xpra-Light_Setup.exe.gpg) |[Xpra-Light.MSI](https://xpra.org/stable/MSWindows/arm64/Xpra-Light.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MSWindows/arm64/Xpra-Light.msi.gpg) |[Xpra-Light.zip](https://xpra.org/stable/MSWindows/arm64/Xpra-Light.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MSWindows/arm64/Xpra-Light.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/stable/MSWindows/arm64/Xpra-Light.json)|
|`x86_64`|beta|[Xpra-Light_Setup.exe](https://xpra.org/beta/windows/Xpra-Light_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/windows/Xpra-Light_Setup.exe.gpg) |[Xpra-Light.MSI](https://xpra.org/beta/windows/Xpra-Light.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/windows/Xpra-Light.msi.gpg) |[Xpra-Light.zip](https://xpra.org/beta/windows/Xpra-Light.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/windows/Xpra-Light.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/beta/windows/Xpra-Light.json)|
|`arm64`|beta|[Xpra-Light_Setup.exe](https://xpra.org/beta/MSWindows/arm64/Xpra-Light_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MSWindows/arm64/Xpra-Light_Setup.exe.gpg) |[Xpra-Light.MSI](https://xpra.org/beta/MSWindows/arm64/Xpra-Light.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MSWindows/arm64/Xpra-Light.msi.gpg) |[Xpra-Light.zip](https://xpra.org/beta/MSWindows/arm64/Xpra-Light.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MSWindows/arm64/Xpra-Light.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/beta/MSWindows/arm64/Xpra-Light.json)|


### Full builds
|Channel|EXE Download|MSI Download|ZIP Download|SBOM|
|-------|------------|------------|------------|----|
|LTS|[Xpra_Setup.exe](https://xpra.org/lts/windows/Xpra_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/windows/Xpra_Setup.exe.gpg) |[Xpra.MSI](https://xpra.org/lts/windows/Xpra.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/windows/Xpra.msi.gpg) |[Xpra.zip](https://xpra.org/lts/windows/Xpra.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/windows/Xpra.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/lts/windows/Xpra.json)|
|stable|[Xpra_Setup.exe](https://xpra.org/stable/windows/Xpra_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/windows/Xpra_Setup.exe.gpg) |[Xpra.MSI](https://xpra.org/stable/windows/Xpra.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/windows/Xpra.msi.gpg) |[Xpra.zip](https://xpra.org/stable/windows/Xpra.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/windows/Xpra.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/stable/windows/Xpra.json)|
|beta|[Xpra_Setup.exe](https://xpra.org/beta/windows/Xpra_Setup.exe) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/windows/Xpra_Setup.exe.gpg) |[Xpra.MSI](https://xpra.org/beta/windows/Xpra.msi) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/windows/Xpra.msi.gpg) |[Xpra.zip](https://xpra.org/beta/windows/Xpra.zip) [![authentication icon](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/windows/Xpra.zip.gpg) | [![sbom](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/cyclonedx-small.png?raw=true)](https://xpra.org/beta/windows/Xpra.json)|


### Alternatives
* you can also install xpra using [MSYS2](http://www.msys2.org/) by running `pacman -S mingw-w64-x86_64-python3-xpra`. There are downsides to this installation method: no nvidia codecs or file association. You can control some of the components and dependencies manually, though this is not easy
* [build from source](https://github.com/Xpra-org/xpra/blob/master/docs/Build/MSWindows.md)
* [html5 client](https://github.com/Xpra-org/xpra-html5)
</details>

## macOS
<details>
  <summary>Download formats</summary>

The macOS download directories ([LTS](https://xpra.org/lts/MacOS/), [stable](https://xpra.org/dists/MacOS/) and [beta](https://xpra.org/beta/MacOS/)) contain:

|Format|Purpose|
|------|-------|
|`PKG`|Structured package format: preferred, will install file association|
|`DMG`|Disk Image: general purpose installer|
</details>

<details>
  <summary>macOS download links</summary>

The latest builds for each MacOS download channel ([LTS](https://xpra.org/lts/MacOS/), [stable](https://xpra.org/stable/MacOS/) and [beta](https://xpra.org/beta/MacOS/)) are:
### Light builds
(only available with the `arm64` beta channel for now)
|Architecture|Format|LTS Download|Stable Download|Beta Download|
|:-----------|:-----|---------------------------:|--------------:|------------:|
|arm64|`DMG`| n/a | n/a |[Xpra-Light.dmg](https://xpra.org/beta/MacOS/arm64/Xpra-Light.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MacOS/arm64/Xpra-Light.dmg.gpg)|
|arm64|`PKG`| n/a | n/a |[Xpra-Light.pkg](https://xpra.org/beta/MacOS/arm64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MacOS/arm64/Xpra-Light.pkg.gpg)|


### Full builds
|Architecture|Format|LTS Download|Stable Download|Beta Download|
|:-----------|:-----|---------------------------:|--------------:|------------:|
|x86_64|`DMG`|[Xpra.dmg](https://xpra.org/lts/MacOS/x86_64/Xpra.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MacOS/x86_64/Xpra.dmg.gpg)|[Xpra.dmg](https://xpra.org/stable/MacOS/x86_64/Xpra.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MacOS/x86_64/Xpra.dmg.gpg)|[Xpra.dmg](https://xpra.org/beta/MacOS/x86_64/Xpra.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MacOS/x86_64/Xpra.dmg.gpg)|
|x86_64|`PKG`|[Xpra.pkg](https://xpra.org/lts/MacOS/x86_64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MacOS/x86_64/Xpra.pkg.gpg)|[Xpra.pkg](https://xpra.org/stable/MacOS/x86_64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MacOS/x86_64/Xpra.pkg.gpg)|[Xpra.pkg](https://xpra.org/beta/MacOS/x86_64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MacOS/x86_64/Xpra.pkg.gpg)|
|arm64|`DMG`|[Xpra.dmg](https://xpra.org/lts/MacOS/arm64/Xpra.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MacOS/arm64/Xpra.dmg.gpg)|[Xpra.dmg](https://xpra.org/stable/MacOS/arm64/Xpra.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MacOS/arm64/Xpra.dmg.gpg)|[Xpra.dmg](https://xpra.org/beta/MacOS/arm64/Xpra.dmg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MacOS/arm64/Xpra.dmg.gpg)|
|arm64|`PKG`|[Xpra.pkg](https://xpra.org/lts/MacOS/arm64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/lts/MacOS/arm64/Xpra.pkg.gpg)|[Xpra.pkg](https://xpra.org/stable/MacOS/arm64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/stable/MacOS/arm64/Xpra.pkg.gpg)|[Xpra.pkg](https://xpra.org/beta/MacOS/arm64/Xpra.pkg) [![signature](https://github.com/Xpra-org/xpra/blob/master/fs/share/xpra/icons/authentication-small.png?raw=true)](https://xpra.org/beta/MacOS/arm64/Xpra.pkg.gpg)|
</details>

These macOS packages are *not notarized*. See
[Can't you just right click?](https://lapcatsoftware.com/articles/unsigned.html)
for installation guidance.

🔴 If MacOS complains that the application is damaged, run:\
`sudo xattr -rd com.apple.quarantine /Applications/Xpra.app`

## Linux

For Fedora, RHEL and its derivatives, Debian, and Ubuntu, install the repository
automatically with:
```shell
curl https://xpra.org/get-xpra.sh | bash
```

Alternatively, run the setup from a source checkout:
```shell
git clone https://github.com/Xpra-org/xpra
cd xpra
./setup.py install-repo
```
Then you can just install `xpra` using your package manager.  
To install the `beta` or `lts` channels, use the `install-beta-repo` or `install-lts-repo` subcommands instead.

### Sub-packages

Starting with version 6, xpra packages make extensive use of [sub-packages](https://github.com/Xpra-org/xpra/blob/master/docs/Build/Packaging.md).

As long as you avoid [buggy downstream packages](https://github.com/Xpra-org/xpra/wiki/Distribution-Packages), installing `xpra` using your package manager should install the client and server components as well as most picture codecs and audio support.  


### Repository contents

The repositories contain more than just the `xpra` packages themselves.

#### Dependencies

Many distributions do not ship all of the libraries that xpra needs, or only ship versions which are too old,
or built without the features required.  
Those dependencies are rebuilt and shipped from the same repositories, so that installing `xpra` pulls in
everything it needs without having to install anything by hand.

Which dependencies have to be provided varies from one distribution to another - and even between different
releases of the same distribution:
* `Fedora` already provides almost everything, so only a handful of packages are added
* the `RHEL` clones (`AlmaLinux`, `RockyLinux`, `OracleLinux`, `CentOS Stream`) need many more, and the
version 9 builds also target a newer interpreter (`python3.12`) than the system `python3.9`, which means that
every Python module has to be rebuilt for it
* `AlmaLinux 10` also needs codec libraries that `Fedora` can get from [rpmfusion](https://rpmfusion.org/)
* `Debian` and `Ubuntu` need very few extra packages

<details>
  <summary>Examples of packages provided</summary>

Python modules built for at least some of the supported distributions:

|Package(s)|Used for|
|----------|--------|
|`python3-aioquic`, `python3-pylsqpack`|[QUIC transport](https://github.com/Xpra-org/xpra/blob/master/docs/Network/QUIC.md)|
|`python3-pycuda`, `python3-pynvml`|[NVIDIA hardware accelerated encoders](https://github.com/Xpra-org/xpra/blob/master/docs/Usage/NVENC.md)|
|`python3-pyopengl`|[client OpenGL rendering](https://github.com/Xpra-org/xpra/blob/master/docs/Usage/Client-OpenGL.md)|
|`python3-fido2`, `python3-pyu2f`|[authentication modules](https://github.com/Xpra-org/xpra/blob/master/docs/Usage/Authentication.md)|
|`python3-pillow`, `python3-numpy`|picture [encodings](https://github.com/Xpra-org/xpra/blob/master/docs/Usage/Encodings.md)|
|`python3-cairo`, `pygobject3`, `python3-pyxdg`, `python3-dbus`|GTK client and server|
|`python3-uinput`|virtual input devices|
|`python3-cython`, `python3-setuptools`, `python3-wheel`|build time only|

Other components:

|Package(s)|Used for|
|----------|--------|
|`openh264`, `libyuv`|video encoding and colourspace conversion|
|`xorg-x11-drv-dummy` / `xserver-xorg-video-dummy`|the patched [dummy driver](https://github.com/Xpra-org/xpra/blob/master/docs/Usage/Xdummy.md) used by seamless and desktop servers|
|`gstreamer1-plugin-timestamp`|GStreamer plugin used for extracting monotonic timestamps from audio buffers|

The exact list of packages built for each RPM target, and the order in which they are built, can be found in
[`packaging/rpm/distros`](https://github.com/Xpra-org/xpra/tree/master/packaging/rpm/distros).
</details>

Because these packages are built specifically for xpra, they may be more recent than the ones from your
distribution and your package manager will usually prefer them.

#### Other Xpra-org projects

The same repositories also provide other projects from [Xpra-org](https://github.com/Xpra-org):

|Package|Project|Description|
|-------|-------|-----------|
|`xpra-html5`|[xpra-html5](https://github.com/Xpra-org/xpra-html5)|the HTML5 client served by the server's web server - usually installed with `xpra` as a recommended package|
|`go-xpra`|[go-xpra](https://github.com/Xpra-org/go-xpra)|minimal client written in Go|
|`rust-xpra`|[rust-xpra](https://github.com/Xpra-org/rust-xpra)|client written in Rust|

These clients are lightweight alternatives to the regular Python client - see the
[client feature comparison](https://github.com/Xpra-org/xpra/blob/master/docs/Usage/Clients.md) for details.


### RPM distributions

<details>
  <summary>RPM repository setup and download links</summary>

1. Download the chosen repository file (`stable`, `lts`, or `beta`) into
   `/etc/yum.repos.d` as root.

For example, on Fedora:
```shell
DISTRO=Fedora
# also available:
# DISTRO=almalinux
# DISTRO=rockylinux
# DISTRO=oraclelinux
# (RedHat and CentOS should use 'almalinux' here)
REPO="xpra"
# also available:
# REPO="xpra-lts"
# REPO="xpra-beta"
wget -O /etc/yum.repos.d/xpra.repo https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/$DISTRO/${REPO}.repo
```
2. Install Xpra with:

`dnf install xpra`.

Done!

---

Individual repository files can be found here:

|Distribution|LTS Repository file|Stable Repository file|Beta Repository File|Extra Notes|
|------------|-------------------|----------------------|--------------------|-----------|
|[Fedora](https://getfedora.org/)|[xpra-lts.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/Fedora/xpra-lts.repo)|[xpra.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/Fedora/xpra.repo)|[xpra-beta.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/Fedora/xpra-beta.repo)||
|[AlmaLinux](https://almalinux.org/)|[xpra-lts.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/almalinux/xpra-lts.repo)|[xpra.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/almalinux/xpra.repo)|[xpra-beta.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/almalinux/xpra-beta.repo)|enable `crb` and `EPEL`|
|[RockyLinux](https://rockylinux.org/)|[xpra-lts.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/rockylinux/xpra-lts.repo)|[xpra.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/rockylinux/xpra.repo)|[xpra-beta.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/rockylinux/xpra-beta.repo)| enable `crb` and `EPEL`|
|[OracleLinux](https://www.oracle.com/linux/)|[xpra-lts.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/oraclelinux/xpra-lts.repo)|[xpra.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/oraclelinux/xpra.repo)|[xpra-beta.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/oraclelinux/xpra-beta.repo)| enable `codeready_builder` and `EPEL`|
|[Red Hat Enterprise Linux](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux)|use AlmaLinux repository|use AlmaLinux repository|use AlmaLinux repository||
|[CentOS](https://www.centos.org/)|use AlmaLinux repository|use AlmaLinux repository|use AlmaLinux repository||
|[CentOS Stream](https://www.centos.org/)|[xpra-lts.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/CentOS-Stream/xpra-lts.repo)|[xpra.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/CentOS-Stream/xpra.repo)|[xpra-beta.repo](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/CentOS-Stream/xpra-beta.repo)||


Starting with version 5, the RPM packages depend on [rpmfusion](https://rpmfusion.org/) packages for some codecs, RHEL and clones also depend on [EPEL](https://docs.fedoraproject.org/en-US/epel/) packages.  
To enable `crb`: `dnf config-manager --set-enabled crb`  
You can also [build your own RPM packages](https://github.com/Xpra-org/xpra/blob/master/docs/Build/RPM.md).
Unreleased distributions (ie: `Fedora Rawhide`) should use the beta repositories, your mileage may vary.
</details>


### Debian-based distributions
<details>
  <summary>Debian repository setup and download links</summary>

1. Ensure the SSL certificates are up to date:
  `sudo apt install ca-certificates`
2. Import the package-signing key:
  ```shell
  sudo wget -O "/usr/share/keyrings/xpra.asc" https://xpra.org/xpra.asc
  ```
  (if the file already exists, you may [hit some problems](https://github.com/orgs/Xpra-org/discussions/3960#discussioncomment-6703203) )
3. Download the appropriate repository file from the table below into
   `/etc/apt/sources.list.d` as root:\
  `cd /etc/apt/sources.list.d ; wget $REPOFILE`
4. Run `apt update ; apt install xpra`.

|Distribution|LTS Repository File|Stable Repository File|Beta Repository File|
|:-----------|:------------------|:---------------------|:-------------------|
|[Debian Bullseye](https://wiki.debian.org/DebianBullseye)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/bullseye/xpra-lts.sources)|not available|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/bullseye/xpra-beta.sources)|
|[Debian Bookworm](https://www.debian.org/releases/bookworm/)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/bookworm/xpra-lts.sources)|[xpra.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/bookworm/xpra.sources)|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/bookworm/xpra-beta.sources)|
|[Debian Trixie](https://wiki.debian.org/DebianTrixie)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/trixie/xpra-lts.sources)|[xpra.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/trixie/xpra.sources)|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/trixie/xpra-beta.sources)|
|[Debian Forky](https://wiki.debian.org/DebianForky)|_(*)_ use beta only|_(*)_ use beta only|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/forky/xpra-beta.sources)|
|[Debian Sid](https://www.debian.org/releases/sid/)|_(*)_ use beta only|_(*)_ use beta only|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/sid/xpra-beta.sources)|
|[Ubuntu Jammy Jellyfish](https://releases.ubuntu.com/22.04/)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/jammy/xpra-lts.sources)|[xpra.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/jammy/xpra.sources)|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/jammy/xpra-beta.sources)|
|[Ubuntu Noble Nombat](https://launchpad.net/ubuntu/noble)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/noble/xpra-lts.sources)|[xpra.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/noble/xpra.sources)|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/noble/xpra-beta.sources)|
|[Ubuntu Resolute Raccoon](https://launchpad.net/ubuntu/resolute)|[xpra-lts.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/resolute/xpra-lts.sources)|[xpra.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/resolute/xpra.sources)|[xpra-beta.sources](https://raw.githubusercontent.com/Xpra-org/xpra/master/packaging/repos/resolute/xpra-beta.sources)|



The DEB repositories may require the "universe" repository source to be activated to get all the features.  
_(*)_ Distributions that do not provide a stable ABI should enable the beta repository.  
_(*)_ Older distributions can only run xpra 5.x and not later versions.
</details>

<details>
  <summary>Example: install the stable repository on Ubuntu Noble Numbat</summary>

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

---

[← Wiki home](./Home) · [Supported platforms](./Platforms) · [Supported versions](./Versions) · [Build status](./Build-Status)
