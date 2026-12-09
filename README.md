# Portable 3D viewer using OpenGL ES 2

## Building

```sh
$ git clone git://darapsa.org/libproductviewer.git
$ cd libproductviewer
$ mkdir build
$ cd build
```

### Android
```
$ cmake -DCMAKE_BUILD_TYPE:STRING=Release -DCMAKE_TOOLCHAIN_FILE:FILEPATH=$ANDROID_NDK_ROOT/build/cmake/android.toolchain.cmake -DANDROID_ABI:STRING=arm64-v8a -DANDROID_PLATFORM:STRING=21 -DBUILD_SHARED_LIBS:BOOL=ON ..
$ make -j`nproc`
$ make install
```

### Arch
```
$ sudo pacman -S libglvnd stb
$ cmake -DCMAKE_BUILD_TYPE:STRING=Release -DBUILD_SHARED_LIBS:BOOL=ON ..
$ make -j`nproc`
$ makepkg -R
$ sudo pacman -U libproductviewer-`date +%y.%m.%d`-1-`uname -m`.pkg.tar.*
$ sudo pacman -U libproductviewer-*-`uname -m`.pkg.tar.*
$ sudo pacman -D --asdeps libglvnd
```

### Debian
```
$ sudo apt install libgles-dev libstb-dev
$ cmake -DCMAKE_BUILD_TYPE:STRING=Release -DBUILD_SHARED_LIBS:BOOL=ON ..
$ make -j`nproc`
$ cpack -G DEB
$ sudo apt install ./libproductviewer-`date +%y.%m.%d`-`uname -s`.deb
```

### Emscripten
```
$ emcmake cmake -DCMAKE_BUILD_TYPE:STRING=Release -DCMAKE_TOOLCHAIN_FILE:FILEPATH=/usr/local/lib/emscripten/cmake/Modules/Platform/Emscripten.cmake
$ emmake make -j`nproc`
$ emmake make install
```

### Fedora
```
$ sudo dnf install libglvnd-devel stb-devel
$ cmake -DCMAKE_BUILD_TYPE:STRING=Release -DBUILD_SHARED_LIBS:BOOL=ON ..
$ make -j`nproc`
$ cpack -G RPM
$ sudo dnf install libproductviewer-`date +%y.%m.%d`-`uname -s`.rpm
```

### FreeBSD
```
$ su -
# portmaster graphics/libglvnd devel/stb
# exit
$ cmake -DCMAKE_BUILD_TYPE:STRING=Release -DBUILD_SHARED_LIBS:BOOL=ON ..
$ make -j`nproc`
$ cpack -G FREEBSD
$ sudo pkg add libproductviewer-`date +%y.%m.%d`-`uname -s`.pkg
$ sudo pkg set -yA 1 libglvnd
```

### iOS
```
$ sudo port install stb
$ cmake -DCMAKE_BUILD_TYPE:STRING=Release -DCMAKE_SYSTEM_NAME:STRING=iOS -DCMAKE_OSX_SYSROOT:PATH=`xcrun --sdk iphoneos --show-sdk-path` -DCMAKE_OSX_DEPLOYMENT_TARGET:STRING=15 ..
$ make -j`sysctl -n hw.ncpu`
```

### macOS
```
$ sudo port install stb
$ cmake -DCMAKE_BUILD_TYPE:STRING=Release -DBUILD_SHARED_LIBS:BOOL=ON -DCMAKE_OSX_DEPLOYMENT_TARGET:STRING=11 ..
$ make -j`sysctl -n hw.ncpu`
```
