# Source Distributions - Getting Started

Source distributions are available on pypi for those who want to build their own binaries without scripting and in some cases without much hassle.

## Prerequisites

It is recommended to perform the sdist build procedure in a venv.

You need everything listed as a prerequisite to build Blender from sources as listed in the [building Blender wiki page](https://wiki.blender.org/wiki/Building_Blender). Additionally, to install the CUDA and Optix releases you must get the appropriate SDK for CUDA and Optix for your platform. See [building Blender with CUDA and Optix](https://wiki.blender.org/wiki/Building_Blender/CUDA)

> 📝 **NOTE**: A good guide for Command line ubuntu can be seen [here](https://medium.com/@exesse/cuda-10-1-installation-on-ubuntu-18-04-lts-d04f89287130)

You also need `future-fstrings` to build.

You need `twine` and `wheel` if you plan to create distributables.

we can wrap all this up in a few commands (with pythonpy):

```bash
py -3.7-64 -m venv venv
source venv/bin/activate
py -m pip install -U pip future-fstrings twine wheel
```

## Installation

Installing using a source distribution can be completed through pip:

```
pip install bpy ---no-binary
```