# Building on RPM distributions (Fedora, CentOS / RHEL)
* for more general information, see [building](./Building) first
* for RPM packaging, see [packaging](./Packaging)
* these instructions are valid for the current versions only, older `Python2` / `GTK2` builds require slightly different dependencies

# Build requirements
You may also refer to the more generic list of [dependencies](./Dependencies)

## Required packages:
    dnf install gcc gcc-c++ \
                libXtst-devel libXdamage-devel libxkbfile-devel \
                python3-devel python3-Cython \
                python3-gobject pygobject3-devel python3-cairo-devel \
                gtk3-devel gobject-introspection-devel \
                redhat-rpm-config


## For [Xdummy](./Xdummy) support:

    dnf install xorg-x11-server-Xorg xorg-x11-drv-dummy xorg-x11-xauth xorg-x11-xkb-utils
Otherwise, just can also just use `Xvfb`:

    dnf install xorg-x11-server-Xvfb


## Cython
`RHEL7` / `CentOS7` users may want to install [Cython](http://www.cython.org/) from the [xpra.org repositories](./Download) which include a more up to date version of Cython.


## Video Codecs
For video encoding support, install the private libraries and their development headers from from the [xpra.org repositories](./Download):

    dnf install ffmpeg-xpra-devel x264-xpra-devel
Building against the default (and often outdated) host libraries or using third-party repositories (`EPEL`, `rpmfusion`, etc) is not recommended and not supported.


## OpenGL
For [OpenGL accelerated client rendering](./ClientRendering-OpenGL) support, add this runtime dependency:
    dnf install python3-pyopengl


# Build

    python3 ./setup.py install --without-html5 --without-printing

When building against the private video codec libraries, you must point the compiler and linker to their location, ie for 64-bit:

    python3 ./setup.py install \
        --rpath=/usr/lib64/xpra --pkg-config-path=/usr/lib64/xpra/pkgconfig
        --without-html5 --without-printing
