### Prerequisites

- OSX 10.9.5 (other versions may work)
- XCode 6.1.1
- [Command Line Tools (OSX 10.9) for XCode 6.1.1](https://developer.apple.com/download)
- [NDK r10b](https://developer.android.com/tools/sdk/ndk) (any version supporting GCC 4.8 should work)

### Starting point

- The `chr_31` branch in the [Spidermonkey repo](https://github.com/arielm/Spidermonkey/tree/chr_31)
- In Terminal: `cd Spidermonkey`

### iOS

```
cd js/src/build-ios
export RELEASE_DIR=../../../blocks/Spidermonkey31
./build.sh
```

**Notes:**
- The build is tuned for maximum performance
- JIT is disabled (reason: not allowed by Apple)
- Supported targets: release-mode; device-only (armv7, arm64)

### Android

**Prerequisite:** a `NDK_ROOT` variable pointing to your NDK directory, e.g. `export NDK_ROOT=$HOME/android-ndk`
```
cd js/src/build-android
./build.sh
```

**Notes:**
- The build is tuned for maximum performance
- JIT is enabled
- Supported targets: device-only (armeabi-v7a)

### OSX

```
cd js/src/build-osx
./build.sh
```

The current directory should now be ready for OSX development.

**Notes:**
- Do not remove the numerous `.o` files nor the large `libjs_static.a` file, since the *symbols* they contain will facilitate development (e.g. debugging Spidermonkey's code in XCode, etc.)
- It is possible to use features which are not part of Spidermonkey's *public API*
- JIT is enabled
- Supported targets: debug-mode; 64-bit architecture (x86_64)