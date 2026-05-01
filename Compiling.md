- [Linux](#linux)
  - [gcc 7.0+](#gcc-70)
  - [cmake 3.10.2+](#cmake-3102)
  - [boost 1.72.0+](#boost-1720)
  - [trojan plus](#trojan-plus)
- [Windows](#windows)
  - [Visual Studio 2019+](#visual-studio-2019)
  - [boost 1.72.0+](#boost-1720-1)
  - [cmake for windows](#cmake-for-windows)
  - [trojan plus](#trojan-plus-1)
- [MacOS](#macos)
  - [XCode 14+](#xcode-14)
  - [boost cmake](#boost-cmake)
  - [trojan plus](#trojan-plus-2)
- [Android](#android)
  - [Android NDK](#android-ndk)
  - [Pre-built libraries](#pre-built-libraries)
  - [Build](#build)
- [iOS](#ios)
  - [Xcode 17.0+](#xcode-170)
  - [Pre-built libraries](#pre-built-libraries-1)
  - [Build](#build-1)
- [Troubleshooting](#troubleshooting)
  - [Set explicit include/libraries paths for cmake](#set-explicit-includelibraries-paths-for-cmake)
    - [Boost paths](#boost-paths)

## Linux

Here is a simple guide for you to compiling trojan plus, but it's for CentOS, you can modify it for your own system.

### gcc 7.0+

Check your gcc version first, if your system is low then CentOS 8, it may show: 

```shell
gcc --version
gcc (GCC) 4.8.5 20150623 (Red Hat 4.8.5-39)
Copyright © 2015 Free Software Foundation, Inc.
```

It's smaller than 7.0, so you need upgrade your dev tools:

```shell
yum install centos-release-scl -y
yum install devtoolset-8 -y
scl enable devtoolset-8 bash
```

This one of upgrade gcc ways, you can google another way to make sure your gcc version is higher than 7.0.

### cmake 3.10.2+

```shell
curl -LO https://github.com/Kitware/CMake/releases/download/v3.28.0/cmake-3.28.0.tar.gz
tar xvf cmake-3.28.0.tar.gz
cd cmake-3.28.0
./bootstrap --
make -j$(nproc) install
cd ..
rm -rf cmake-3.28.0.tar.gz cmake-3.28.0
```


### boost 1.72.0+

**Recommended: Boost 1.85.0+ for stable async_wait support**

```shell
curl -LO https://boostorg.jfrog.io/artifactory/main/release/1.85.0/source/boost_1_85_0.tar.gz
tar xvf boost_1_85_0.tar.gz
cd boost_1_85_0
./bootstrap.sh
./b2 -j$(nproc) --with-system --with-program_options variant=release link=static threading=multi runtime-link=shared install
cd ..
rm -rf boost_1_85_0.tar.gz boost_1_85_0
```

### trojan plus

wolfSSL is bundled as a git submodule and built from source automatically — no separate SSL library installation is needed.

```shell
git clone --recurse-submodules https://github.com/Trojan-Plus-Group/trojan-plus.git

cd trojan-plus
mkdir build
cd build

cmake -DFORCE_TCP_FASTOPEN=ON -DBoost_USE_STATIC_LIBS=ON ..

make
make install
```

## Windows

### Visual Studio 2019

[Download](https://visualstudio.microsoft.com/zh-hans/vs/community/) Visual Studio 2019 Community version and install for C/C++ developer (all C/C++ components)

### boost 1.72.0+

**Recommended: Boost 1.85.0+ for stable async_wait support**

Then [download](https://www.boost.org/users/download/) boost 1.85.0+ for windows and decompress it, compile with following cmd:

```cmd
cd <boost_dir>
bootstrap.bat
b2 --with-system --with-program_options variant=release link=static threading=multi runtime-link=shared
```

### cmake for windows

[Download](https://cmake.org/download/) cmake 3+ for windows, you can choose standardalone version to avoid install. Please remember the install/decompress directory, can be in *D:\cmake-3.17.2-win64-x64*.

### trojan plus

wolfSSL is bundled as a git submodule and built from source automatically — no separate SSL library installation is needed.

```cmd
git clone --recurse-submodules https://github.com/Trojan-Plus-Group/trojan-plus.git

cd trojan-plus
md build
cd build

<cmake-dir>\bin\cmake -DBoost_INCLUDE_DIR="<boost_dir>" -DBoost_USE_STATIC_LIBS=ON ..

<cmake-dir>\bin\cmake --build . --config Release
```

The executable binary file should be in trojan-plus\build\Release.


## MacOS

### XCode 14+

Download Xcode 14+ from the App Store. We recommend **macOS 10.14 (Mojave)** or newer.

### boost cmake

Open Terminal and install dependencies via Homebrew:

```shell
brew install boost cmake
```

### trojan plus

wolfSSL is bundled as a git submodule and built from source automatically — no separate SSL library installation is needed.

```shell
git clone --recurse-submodules https://github.com/Trojan-Plus-Group/trojan-plus.git

cd trojan-plus
mkdir build
cd build

cmake -DBoost_USE_STATIC_LIBS=ON -DCMAKE_OSX_DEPLOYMENT_TARGET=10.14 ..
make
strip -SXTx trojan
```

## Android

### Android NDK

Download and install Android NDK r19+ (tested with r23b).

### Pre-built libraries

Ensure you have the `trojan-plus-android-libs` directory with pre-built Boost libraries for Android.

### Build

Build the Android shared library (.so):

```bash
./build_android_so.sh /path/to/android-ndk
```

This will build for multiple architectures (armeabi-v7a, arm64-v8a, x86, x86_64) and output to `android_lib/<arch>/libtrojan.so`.

Options:
- Add `-r` for clean build: `./build_android_so.sh /path/to/android-ndk -r`

## iOS

### Xcode 17.0+

Download Xcode 17.0+ from the App Store.

### Pre-built libraries

Initialize and build the iOS libraries submodule:

```bash
git submodule update --init --recursive
cd trojan-plus-ios-libs
./make_boost.sh
cd ..
```

This will build Boost 1.85.0 for iOS.

### Build

Build the iOS static library (.a) and XCFramework:

```bash
./make_ios.sh /Applications/Xcode.app -r
```

This will build for all iOS architectures (iphoneos arm64, iphonesimulator arm64/x86_64) and create an XCFramework at `ios_lib/trojan.xcframework`.

Options:
- Add `-r` for clean build

**Note**: The iOS build creates a static library suitable for integration into iOS applications (e.g., MAUI apps).

## Troubleshooting

### Set explicit include/libraries paths for cmake

If you meet some link error such as:

```shell
CMakeFiles/trojan.dir/src/core/config.cpp.o: In function `Config::prepare_ssl_context(...)':
collect2: error: ld returned 1 exit status
```

These **"ld returned 1 exit status error"** tell you some symbols cannot be found (undefined reference), please set a explicit path for it. These paths might not be same in each different system.

#### Boost paths

**Note**: Boost 1.72.0+ is required, 1.85.0+ is recommended for stable async_wait support.

* Windows:
  ```
  -DBoost_INCLUDE_DIR="E:/boost_1_85_0"
  ```

* Linux/MacOS:
  ```shell
  -DBoost_INCLUDE_DIR=/usr/local/include/
  -DBoost_LIBRARIES=/usr/local/lib
  ```
