# Node.js for macOS 12 Monterey

Standalone Node.js builds for Intel Macs (x86_64), including npm and npx. These builds can be used as project toolchains for applications such as Brave.

[**Download Node.js 26.13.1**](https://github.com/legacy-macos12-builds/node/releases/tag/node-v26.13.1-macos12-x64) · [All Node.js releases](https://github.com/legacy-macos12-builds/node/releases)

Verify the archive against the published SHA-256 checksum, extract it and add its `bin` directory to the project's PATH. Temporal is disabled in this build.

## Build from source

Use the [official v26.13.1 source archive](https://nodejs.org/dist/v26.13.1/node-v26.13.1.tar.xz), SHA-256 `a7f6204ff63b6a2cd274d48903285abb86ed53a99070e532d4c2fd787457d9e6`. Apply [deployment12.patch](patches/deployment12.patch) with `patch -p1` from the extracted source directory.

The build used Chromium Clang 24 (LLVM revision `86922d51225db089fffb99475eefc4904f79e3c8`), SDK 15.5 with its libc++ headers, and Xcode 14.2 host tools. Set `LLVM_BIN` and `SDKROOT` to the corresponding absolute paths.

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
export CC="$LLVM_BIN/clang" CXX="$LLVM_BIN/clang++"
export SDKROOT MACOSX_DEPLOYMENT_TARGET=12.0
export CFLAGS="-isysroot $SDKROOT -mmacosx-version-min=12.0"
export CXXFLAGS="$CFLAGS -nostdinc++ -isystem $SDKROOT/usr/include/c++/v1"
export LDFLAGS="$CFLAGS"
./configure --prefix="$PWD/install" --dest-cpu=x64 --v8-disable-temporal-support
make -j12
make install
```

## Related projects

[Brave](https://github.com/legacy-macos12-builds/brave), [Electron](https://github.com/legacy-macos12-builds/electron) · [Stay on Monterey](https://stayonmonterey.fyi/) · [Original combined repository](https://github.com/amstel8/legacy-brave-electron-opengl)
