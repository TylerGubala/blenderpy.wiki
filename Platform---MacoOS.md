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