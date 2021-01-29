![MS Windows](https://xpra.org/icons/windows.png)

# Setup
* install [MSYS2](https://www.msys2.org/) and update the system: run `pacman -Syu` until all the updates are applied
* from a MinGW shell, run this setup script: [MINGW_SETUP.sh](../blob/master/win32/MINGW_SETUP.sh)


# Optional dependencies
* install [TortoiseSVN](https://tortoisesvn.net/) to support SSH via plink
* to build [NVENC](./NVENC) or NVFBC support:
    * [CUDA](https://developer.nvidia.com/cuda-downloads)
    * [visualstudio](https://visualstudio.microsoft.com/) or [visualstudio express](https://visualstudio.microsoft.com/vs/express/)

To be able to generate EXE packages:
* install [verpatch](https://github.com/pavel-a/ddverpatch)
* install [InnoSetup](http://www.jrsoftware.org/isinfo.php)


# Build
From the source directory, just run the build script [win32/MINGW_BUILD.sh](../blob/master/win32/MINGW_BUILD.sh)