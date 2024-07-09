If you want to modify this fork (perhaps to add your own AST matchers or contribute back changes), this document describes how to build it from source on Windows.

## Prerequisites

To build this fork from source, you'll need:

- CMake, installed underneath "C:\Program Files".
- Visual Studio / C++ toolchain.

## Building

Then, at an Administrative PowerShell prompt in the directory where you've cloned this repository, run:

```
.redpoint\build.ps1
```

This will generate Visual Studio projects underneath `build\win64\debug` and `build\win64\release`, and then build the Release version. If you want to build in Debug, you can pass `-Debug` to the script. Note that each `build` directory will only have a VS configuration for either Debug or Release, but not both since the LLVM build scripts cause unnecessary rebuilding when swapping configurations in VS if the same directory is used for multiple configurations.

The Debug build of Clang/LLVM is only really suitable when testing small C++ files. The Debug compiler is simply too slow to actually build Unreal Engine code, so for any testing against Unreal C++, you'll need to use the Release build instead (and probably just add logging with `llvm::errs() << "some test message\n";` where needed).

## Installing

To install your source build and use it with the Unreal Engine build system, use `-Install`. This will build (if needed) and install the Release build underneath `C:\Program Files\LLVM`. If you have an existing build of LLVM, it will overwrite it. You must be at an Administrative terminal to use `-Install`, or you'll get permission errors.

If you want to install only (and skip potentially building if out-of-date), use `-InstallOnly` instead of `-Install`.
