# Building Blender as Python Module on Mac

`bpy.so` can be built on MacOS but is not perfect. It is missing the Audaspace (and therefore audio) and OpenMP (and therefore parallelism) functionality.

To facilitate the building of Blender as a Python module, a custom script will be made in your home directory.

Enter a terminal session and create a new file with

```bash
nano build_bpy.sh
```

A terminal based text editor will come up. Into it, type in the below script.

```bash
mkdir .blenderpy
mkdir .blenderpy/${1:-master}
cd .blenderpy/${1:-master}
git clone http://git.blender.org/blender.git -b ${1:-master}
cd blender
git submodule update --remote
git submodule update --init --recursive
git submodule foreach git checkout master
git submodule foreach git pull --rebase origin master
make update
cd ..
mkdir build_darwin_bpy_custom
cd build_darwin_bpy_custom

cmake ../blender -DWITH_PLAYER=OFF -DWITH_PYTHON_INSTALL=OFF -DWITH_PYTHON_MODULE=ON -DWITH_OPENMP=OFF -DWITH_AUDASPACE=OFF

make install -j$(nproc) | tee ../build_darwin_bpy_custom_build.log

mkdir ../build_darwin_bpy_custom_test

${2:-python3.7} -m venv ../build_darwin_bpy_custom_test/venv

cp bin/bpy.so ../build_darwin_bpy_custom_test/venv/lib/${2:-python3.7}/site-packages
mkdir ../build_darwin_bpy_custom_test/venv/lib/${2:-python3.7}/Resources
find bin -maxdepth 1 -type d -exec cp -R {} ../build_darwin_bpy_custom_test/venv/lib/${2:-python3.7}/Resources \;

../build_darwin_bpy_custom_test/venv/bin/${2:-python3.7} -c "import bpy; bpy.ops.render.render(write_still=True)" | tee ../build_darwin_bpy_custom_test.log
```

Press [Ctrl]+[X] to save the file. Save the buffer over the previous file (don't change the name) Then add execution permissions like so once you are back in the terminal.

```bash
chmod u+x build_bpy.sh
```

Now you can build Blender using the script the following way:

```bash
./build_bpy.sh v2.80 python3.7
```

Where `v2.80` is the release of Blender you want to build and `python3.7` is the Python version it targets.

If both arguments are left out it will simply grab Blender at the `master` branch and test it against Python 3.7.

Build files are located at `.blenderpy/TAG_YOU_CHOSE/build_darwin_bpy_custom/bin`.