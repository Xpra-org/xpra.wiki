# Platform specific instructions:
Please refer to the instructions most appropriate for your build platform:
* [Fedora, CentOS / RHEL](./Building-RPM)
* [Debian and Ubuntu](./Building-Debian)
* [MS Windows](./Building-MSWindows)
* [MacOS](./Building-MacOS)
* [FreeBSD](./Building-FreeBSD)
* [Others](./Building-Other)

# Overview
Before attempting to build from source, make sure that all the required [dependencies](Dependencies) are installed.

The platform specific documentation above usually also includes the commands required for installing the build time dependencies.


# Download the xpra source code
Use one of the following locations:
* `github`: https://github.com/Xpra-org/xpra and https://github.com/Xpra-org/xpra-html5
* `pypi`: https://pypi.org/project/xpra/ (releases only)
* `xpra.org`: https://xpra.org/src/ (releases only)

# Build
* run `python3 ./setup.py install`

# Caveats
* **Do not** mix source installation with binary packages. Remove one completely before installing the other
* Current versions of xpra require python3, for python2 use the 3.x LTS branch - see [versions](./Versions)