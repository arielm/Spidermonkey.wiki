Changes needed to migrate to SpiderMonkey v22

## API Changes

- No API changes.

## Patched files

### build-*
Adds build-ios, build-osx, build-android and build-win32 scripts

- Build scripts: https://github.com/ricardoquesada/Spidermonkey/commit/0b50c307fdf16ea2e9588ca01fe51c152acaa77a

### configure.in, configure, aclocal.m4, ios.m4
Adds iOS options
- configure.in: https://github.com/ricardoquesada/Spidermonkey/commit/3e5601c08cf73a878f7d935eae292dca93088d99
- configure: https://github.com/ricardoquesada/Spidermonkey/commit/5ac399896f78cba9a289815d127679b722f118c6
- aclocal.m4: https://github.com/ricardoquesada/Spidermonkey/commit/3e5601c08cf73a878f7d935eae292dca93088d99
- ios.m4: https://github.com/ricardoquesada/Spidermonkey/commit/da558940ed31614476e6daf410582eb768bb07d7

### Android.mk
Needed to compile Android
- Android.mk: https://github.com/ricardoquesada/Spidermonkey/commit/047d305ceddc22938dbe446826fc8cbd869c6a31

### methodjit/Logging.h
Disables JIT on debug.
- Logging.h: https://github.com/ricardoquesada/Spidermonkey/commit/3e5601c08cf73a878f7d935eae292dca93088d99

### vm/NumericConversions.h
Disables ARM assembly optimizations when using clang
- NumericConversions.h: https://github.com/ricardoquesada/Spidermonkey/commit/3e5601c08cf73a878f7d935eae292dca93088d99

### vm/SPSProfiler.cpp
XXX MISSING XXX
Includes inlines. Needed for i386 Simulator. Otherwise it won't link.
- https://github.com/ricardoquesada/Spidermonkey/commit/bacf985ab11ffd0f90ad07606b3e6b00a32d8ab2

### jspubtd.h
Disables "DEBUG" class id in order to have ABI compatibility between DEBUG and RELEASE builds
- jspubtd.h: https://github.com/ricardoquesada/Spidermonkey/commit/3e5601c08cf73a878f7d935eae292dca93088d99

### Makefile.in
XXX MISSING XXX
Disables YARR_JIT on iOS devices
- Makefile.in: https://github.com/ricardoquesada/Spidermonkey/commit/85ff3aeda795c94464cffbe9beaca147a64262d2
