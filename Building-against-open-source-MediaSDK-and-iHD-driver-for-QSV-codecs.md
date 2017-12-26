## get libva:

Fetch the code [libva](https://github.com/01org/libva)
You can check the `.travis.yml` on how to build and install it.

NOTE:
if your system has already installed libva, be sure to remove it
or configuring the build script to override it. 
E.g. on Ubuntu, you can use below command to overwrite installed libva package.
`./configure --prefix=/usr --libdir=/usr/lib/x86_64-linux-gnu/`

## get libva-utils:

Fetch the code [libva-utils](https://github.com/01org/libva-utils).
and follow the steps in `.travis.yml` to install dependencies and build the library.

## get iHD driver

Fetch the code [media-driver](https://github.com/intel/media-driver)
and just follow the README to build and install the driver.
Make sure `vainfo` can open iHD driver correctly.
NOTE the driver currently only supports BDW/SKL/CNL.

## get MediaSDK

Clone from [MediaSDK](https://github.com/Intel-Media-SDK/MediaSDK), build and install.
by default, it will install to `/opt/intel/mediasdk/`
Some extra steps are needed to make FFmpeg work against MediaSDK.
```
# mkdir -p /opt/intel/mediasdk/include/mfx/
# cp /opt/intel/mediasdk/include/*.h /opt/intel/mediasdk/include/mfx/
# mv /opt/intel/mediasdk/lib/lin_x64/pkgconfig/mfx.pc /opt/intel/mediasdk/lib/lin_x64/pkgconfig/libmfx.pc
```
You also need to make `pkg_config` can find `libmfx.pc` through:
`export PKG_CONFIG_PATH=/opt/intel/mediasdk/lib/lin_x64/pkgconfig/:$PKG_CONFIG_PATH`
And make sure msdk could find libmfxhw64.so by:
`export LD_LIBRARY_PATH=/opt/intel/mediasdk/lib64/:$LD_LIBRARY_PATH`

## Build Intel_FFmpeg_plugins
Follow the [FFmpeg compilation guide](https://trac.ffmpeg.org/wiki/CompilationGuide) to build it.
Besides software dependencies, you also need some third-party libraries (at least NASM&Yasm is needed).
Please make sure add `--enable-libmfx` during configure.
After compilation, you can play with FFmpeg/QSV.

