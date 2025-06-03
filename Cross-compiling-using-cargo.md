# Cargo target
This example focuses on cross compiling to `arrch64-unknown-linux-gnu` but it can be adapted to other architectures/systems
You can cross compile with cargo.

## Linux -> Windows
`cargo build --target x86_64-pc-windows-gnu`

You will need `mingw-w64-gcc` installed

## Windows -> Linux
`cargo build --target x86_64-unknown-linux-gnu`

## x86-64-linux -> aarch-64-unknown-linux-gnu
`cargo build --target aarch64-unknown-linux-gnu`

### Required dependencies
To cross compile to `aarch64-unknown-linux-gnu`  will need various libx11 dependencies and mesa extracted to the sysroot as defined in the toolchain.cmake file:
These dependencies can be downloaded at the [arch linux arm website](https://archlinuxarm.org/packages).
```cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR aarch64)

set(CMAKE_C_COMPILER /usr/bin/aarch64-linux-gnu-gcc)
set(CMAKE_CXX_COMPILER /usr/bin/aarch64-linux-gnu-g++)

# Specify the sysroot
set(CMAKE_SYSROOT /usr/aarch64-linux-gnu/)
# Set additional paths for includes and libraries if needed
set(CMAKE_FIND_ROOT_PATH ${CMAKE_SYSROOT})

#set(CMAKE_LIBRARY_PATH "/usr/aarch64-linux-gnu")
set(OPENGL_INCLUDE_DIR "/usr/aarch64-linux-gnu/")

# Make sure CMake searches in the sysroot first
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)

# Note that these deps will need to be extracted to CMAKE_SYSROOT.
# these deps.tar.gz stores its contents under a usr folder of which should just be extracted to "/usr/aarch64-linux-gnu"
# thus replacing whatever is in the contents of its /usr/aarch64-linux-gnu/usr
# tar -zxvf libx11.tar.gz /usr/aarch64-linux-gnu/
#libx11
#libxcb
#libxcursor
#libxext
#libxfixes
#libxi
#libxinerama
#libxrandr
#libxrender
#mesa
#xorgproto

# If all is working, then "/target/aarch64-unknown-linux/debug/build/raylib-sys-<HASH>/output" should say this:
# -- Including X11 support
# -- Found X11: /usr/aarch64-linux-gnu/usr/include
# If you get something like this:
# X Error of failed request:  GLXBadFBConfig
# it most likely means we compiled with the host systems opengl libs and not the aarch64 ones
```