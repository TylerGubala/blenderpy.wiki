# Build Script for `bpy.so` on Linux Ubuntu

> ⚠️ **Disclaimer**:
>
> These instructions are based on [the Blender Foundation's wiki page for building Blender on Ubuntu](https://wiki.blender.org/wiki/Building_Blender/Linux/Ubuntu). The steps to build Blender can change at any time. For up to date builds, some modifications to the build script may be necessary. Please always check the [Blender Wiki](https://wiki.blender.org/wiki/Building_Blender) for the latest build steps and guidance.

## Prerequisites

Several prerequisites need to be present prior to building Blender. The first set of prerequisites are essential build tools, and the second is a choice between a set of precompiled libraries or source code of necessary libraries.

### Essential Build tools

Prior to build steps, several prerequisite packages need to be installed on the host system. These packages include the executable and libraries necessary to build Blender.

> 📝 **Note**:
>
> This script requires superuser rights, using `sudo`. If you do not know what you are doing, go read up on [Unix permissions](https://www.linux.com/training-tutorials/understanding-linux-file-permissions/) and [the `sudo` command](https://en.wikipedia.org/wiki/Sudo) before proceeding.

### Required libraries

The user must choose either to install precompiled libraries (provided through Blender Foundation's `svn` server) or you can build your own for your platform using the `install_deps.sh` command line utility.

* building the library dependencies from scratch
    - **PRO** almost guaranteed compatibility with your system
    - **CON** more difficult troubleshooting
    - **CON** requires superuser rights (see note above)
* using BF `svn` precompiled libraries
    - **PRO** easy setup, just pull the prebuilt files from `svn`
    - **CON** Not necessarily compatible with your system

The below script will cover each option. If any errors arise in the installation process, it is good to experiment with each option.

## The Build Script

To facilitate the building of Blender as a Python module, a custom script will be made in your home directory.

Enter a terminal session and create a new file with the following command:

```bash
nano build_bpy.sh
```

A terminal based text editor will come up. Into it, type in the below script.

```bash
#/bin/bash
mkdir .blenderpy
mkdir .blenderpy/${1:-master}
cd .blenderpy/${1:-master}
git clone http://git.blender.org/blender.git -b ${1:-master}
cd blender
git submodule update --remote
git submodule update --init --recursive
git submodule foreach git checkout master
git submodule foreach git pull --rebase origin master
case "$3" in
  "--precompiled-libs")
    svn checkout https://svn.blender.org/svnroot/bf-blender/trunk/lib/linux_centos7_x86_64
    ;;
  "--compile-libs")
    ./build_files/build_environment/install_deps.sh
    ;;
  *)
    echo No library build method specified, skipping library retrieval
    ;;
esac
make update
cd ..
mkdir build_linux_bpy_custom
cd build_linux_bpy_custom

cmake ../blender -DWITH_AUDASPACE=OFF -DWITH_PYTHON_INSTALL=OFF -DWITH_PYTHON_MODULE=ON

make install -j$(nproc) | tee ../build_linux_bpy_custom_build.log

mkdir ../build_linux_bpy_custom_test

${2:-python3.7} -m venv ../build_linux_bpy_custom_test/venv

cp bin/bpy.so ../build_linux_bpy_custom_test/venv/lib/${2:-python3.7}/site-packages
find bin -maxdepth 1 -type d -exec cp -R {} ../build_linux_bpy_custom_test/venv/lib/${2:-python3.7}/site-packages \;

../build_linux_bpy_custom_test/venv/bin/${2:-python3.7} -c "import bpy; bpy.ops.render.render(write_still=True)" | tee ../build_linux_bpy_custom_test.log
```

Press [Ctrl]+[X] to save the file. Save the buffer over the previous file (don't change the name) Then add execution permissions like so once you are back in the terminal.

```bash
chmod u+x build_bpy.sh
```

Now you can build Blender using the script the following way:

```bash
./build_bpy.sh v2.80 python3.7 --precompiled-libs
```

Where `v2.80` is the release of Blender you want to build and `python3.7` is the Python version it targets, and optionally `--precompiled-libs` is the library build method.

If both arguments are left out it will simply grab Blender at the `master` branch and test it against Python 3.7.

Build files are located at `.blenderpy/TAG_YOU_CHOSE/build_linux_bpy_custom/bin`.