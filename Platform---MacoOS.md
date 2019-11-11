# Building Blender as Python Module on Mac

`bpy.so` can be built on MacOS but is not perfect. It is missing the Audaspace (and therefore audio) and OpenMP (and therefore parallelism) functionality.

Below is the working build script at the time of writing. It will be a little bit until I can get this working reliably enough to provide a wheel for MacOS.

## Build Script

```bash
export PATH="/Applications/CMake.app/Contents/bin":"$PATH"
echo PATH="/Applications/CMake.app/Contents/bin":"\$PATH" >> ~/.profile
mkdir .blenderpy
cd .blenderpy
mkdir master
cd master
git clone http://git.blender.org/blender.git
cd blender
make update
cd ..
mkdir build_bpy_darwin_custom
cd build_bpy_darwin_custom
cmake ../blender -DWITH_PLAYER=OFF -DWITH_PYTHON_INSTALL=OFF -DWITH_PYTHON_MODULE=ON -DWITH_OPENMP=OFF -DWITH_AUDASPACE=OFF
make install
```

## Installation Script
```bash
python3 -m venv ~/.blenderpy/venv # Or wherever you want your venv

cp bin/bpy.so ~/.blenderpy/venv/lib/python3.7/site-packages

mkdir ~/.blenderpy/venv/python3.7/Resources
# Because of an OSX packaging scheme, Blender's script directory search was changed

cp -R bin/2.82 ~/.blenderpy/venv/lib/python3.7/Resources
```

## Testing out

```bash
source ~/.blenderpy/venv/bin/activate
(venv)python3
```

```bash
Python 3.7.5 (v3.7.5:5c02a39a0b, Oct 14 2019, 18:49:57)
[Clang 6.0 (clang-600.0.57)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
```

_in_

```bash
>>> import bpy
>>> dir(bpy)
```

_out_

```python
['__all__', '__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__path__', '__spec__', 'app', 'context', 'data', 'msgbus', 'ops', 'path', 'props', 'types', 'utils']
```

_in_

```bash
>>> quit()
```

_out_

```bash
Error: Not freed memory blocks: 8, total unfreed memory 0.010223 MB
```