# Support Tiers

|Tier|Status|Bugs Triage|
|----|--------|----------|
|1|Fully supported|guaranteed timely fixes for reproducible bugs|
|2|Partial support|builds are available and should be usable|
|3|Not supported|no guarantees given, even if official builds are available - lowest priority|

# Platforms

|Platform|Architectures|Tier|
|------------|--------|-----|
|MS Windows 10 and 11|`x86_64`|1|
|Fedora & RHEL 8/9|`x86_64`|1|
|Fedora & RHEL 8/9|`arm64` and `riscv64`|2|
|Debian & Ubuntu clients|`x86_64`|2|
|MacOS 12 and later|`x86_64` and `arm64`|2|
|MS Windows 10 and 11|`arm64`|2|
|Everything else|all|3|

Common examples for _"Everything else"_: all 32-bit builds, architectures not listed above (ie: `arm64` and `riscv64` on other platforms), servers running on Debian & Ubuntu, etc..

Notes:
* EOL platforms are not supported at all
* all types of manual, [downstream or third party builds](https://github.com/Xpra-org/xpra/wiki/Distribution-Packages) are tier-3
* the NVidia codecs are only supported for tier-1
* please make sure to test the latest [supported version](./Versions) before [reporting bugs](./Reporting-Bugs), you can [download it here](./Download)
* all proprietary applications are tier-3

# ![Python](https://raw.githubusercontent.com/Xpra-org/xpra/master/fs/share/xpra/icons/python.png) Python
|Branch|Python Versions Supported|
|------------|--------|
|v3.1.x (EOL)|2.7, 3.4+|
|v5.x|[3.6+](https://github.com/Xpra-org/xpra/issues/3592)|
|v6.x|[3.10+](https://github.com/Xpra-org/xpra/issues/3930)|

# Desktop Environments
The client should work with all window managers and desktop environments, though there may be some minor issues with the more exotic variants.  
Both X11 and Wayland environments are supported, but Wayland clients do not yet support quite as many features. (ie: no [Client OpenGL](https://github.com/Xpra-org/xpra/blob/master/docs/Usage/Client-OpenGL.md), more limited clipboard synchronization, etc)  
Installations that do not use the default desktop environment belong in tier-3.

***

# ![Windows](https://raw.githubusercontent.com/Xpra-org/xpra/master/fs/share/xpra/icons/win32.png) Microsoft Windows

Only Microsoft Windows versions 10 and 11 are actively supported.  
Windows 8.x should also work, as well as recent Windows Server editions.

***
# ![MacOS](https://raw.githubusercontent.com/Xpra-org/xpra/master/docs/images/icons/osx.png) MacOS

* requires MacOS version 12.x (aka Monterey) or later
* the application is *not* notarized ([#2441](https://github.com/Xpra-org/xpra/issues/2441) - [workaround](https://lapcatsoftware.com/articles/unsigned.html))

***

# ![BSD](https://raw.githubusercontent.com/Xpra-org/xpra/master/fs/share/xpra/icons/freebsd.png) BSD

All BSD variants should work, but are not regularly tested.
