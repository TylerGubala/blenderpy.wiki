Welcome to the blenderpy wiki!

This repository installs a python module of blender after running

```
pip install bpy
```

## Option 1 - Get prebuilt bdist_wheel from pypi

### Prerequisites

1. A supported python installation with pip installed

### Installation

`py -m pip install bpy-build`

## Option 2 - Build from sources using pypi

### Prerequisites

1. Windows users must have Visual Studio 2013 or later and C++ build tools installed to build from sources
2. ALL users must have an SVN command-line provider to build from sources (see https://stackoverflow.com/questions/1625406/using-tortoisesvn-via-the-command-line) (this is a requirement as it is how we determine the correct release tag to grab, if any)
4. ALL users must have `future-fstrings` installed `pip install -U future-fstrings`
5. Users of Python versions 3.4 and below will probably need to update `setuptools` `pip install -U setuptools`
6. Up-to-date `wheel` (if distributing)

### Installation

`py -m pip install bpy --no-binary`

### How it works

0. Create overriding classes CMakeExtension & BuildCMake, which inheirit from the setuptools classes
    * bpy is a python extension (.pyd) and an instance of CMakeExtension
    * BuildCMake is the command that is run when installing the extension from pip (or running setup.py)
1. Find the best Blender version for this OS, Python version and bitness using `bpy-build` automation
2. Using GitPython, clone Blender sources from https://git.blender.org/
3. Download the appropriate svn library
3. Using `cmake`, configure Blender as a python module
    * https://wiki.blender.org/wiki/Building_Blender/Other/BlenderAsPyModule
    * configure this build solution in the build_temp directory of the bpy package
4. Using `cmake`, build the configured solution
5. Place the built binaries in the built extension parent directory (important!)
6. Relocate the /<Version> directory (i.e: /2.79) into the directory containing the executable from which this installation was spawned (where 'python.exe' is)
7. Clean up using the remaining functionality from the superclasses `build_ext` and `Extension`
8. bpy.pyd/ .so should now be installed into the site-packages

#### Windows and MacOS steps only

Windows and MacOS have special requirements on where to find the Blender scripts. Therefore an additional command needs to be run after installation on these OS platforms.

`bpy_post_install`