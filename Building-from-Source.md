# What this guide is not
* This guide is not intended to teach you the basics of using CMake and its downstream build systems. There are plenty of tutorials on the web that teach this information. This guide is merely a set of instructions for building libroadrunner from source, and it assumes you are familiar with how to compile source code on your target platform.

# Before you begin
* Pre-compiled binaries are already available for [Anaconda](https://www.continuum.io/downloads) and roadrunner is included out-of-the-box with [Tellurium](http://tellurium.analogmachine.org/).
* Using these binaries is much easier than compiling Roadrunner yourself. On the other hand, you may want to build from source if you meet any of the following criteria:
  * You want to contribute to libRoadRunner
  * You want to use the C++ or C API
  * You are running on an older/unsupported platform (but note that we do not guarantee that these instructions will work in such a case)

# Preliminaries
* You must be familiar with the following tools:
  * Git
  * CMake (you can use any front-end but you must be familiar with how to use your front-end)
  * You should have experience with your target toolchain. For example, if you are building using Visual Studio, and the instructions say to build the "INSTALL" target, you should know what this means. Roadrunner supports three different toolchains (Visual Studio, Xcode, and Makefiles).

# Building libroadrunner's dependencies
* Roadrunner has two sets of dependencies: LLVM and non-LLVM
* LLVM
  * For instructions on downloading and compiling LLVM, refer to the [LLVM release page](http://llvm.org/releases/download.html#3.5.2). Make sure you download and compile LLVM 3.5.2. **Note that ONLY VERSION 3.5.2 is supported.**
  * (We recommend using CMake to do an out-of-source build of LLVM. Install it to a non-system-wide directory. The Roadrunner team never uses Autotools to compile LLVM.)
* Non-LLVM
  * All dependencies other than LLVM are hosted in their own repository: https://github.com/sys-bio/libroadrunner-deps
  * Create a directory for storing Roadrunner files. This directory will be referred to as `<root>` hereafter.
  * Create a directory `<root>/source` and run `git clone git@github.com:sys-bio/libroadrunner-deps.git` within this directory
  * Create a directory `<root>/build/libroadrunner-deps` and change to this directory
  * Run CMake with your desired generator and options. Select `<root>/source/libroadrunner-deps` as your source directory. Valid generates are Visual Studio 2014 64- or 32-bit, Xcode, and Unix Makefiles. Refer to the CMake manual on how to set options. The required options are as follows:
```
CMAKE_BUILD_TYPE=Release
CMAKE_INSTALL_PREFIX=<root>/install/roadrunner
```
  * Build and install the project. For Visual Studio, run the INSTALL target. For Xcode, select the install target and hit run. For a Makefile build, run `make install`.

# Building Roadrunner
* Navigate to `<root>/source` and run `git clone git@github.com:sys-bio/roadrunner.git`
* Create a directory `<root>/build/roadrunner` and run CMake with your desired generator (Makefiles, XCode, or Visual Studio). The generator should be the same as the one used for the dependencies. Select `<root>/source/roadrunner` as your source directory. Set the following options:
```
CMAKE_BUILD_TYPE=Release
CMAKE_INSTALL_PREFIX=<root>/install/roadrunner
LLVM_CONFIG_EXECUTABLE=/path/to/llvm-3.5.2/bin/llvm-config
THIRD_PARTY_INSTALL_FOLDER=<root>/install/roadrunner
RR_USE_CXX11=OFF
USE_TR1_CXX_NS=ON for Linux, OFF otherwise
LIBSBML_LIBRARY=<absolute-path-to-libsbml>               # May need to be set manually
LIBSBML_STATIC_LIBRARY=<absolute-path-to-static-libsbml> # May need to be set manually
```
* To build the Python wrapper, add the following options. These paths will, in general, be different across systems. Therefore, please make note of how your specific Python installation is configured and substitute the appropriate paths for the interpreter, library, and include directory below. If you are using Python3, this information may be easily obtained from the [sysconfig](https://docs.python.org/3/library/sysconfig.html) module.
```
BUILD_PYTHON=ON
PYTHON_EXECUTABLE=/path/to/python-interp
PYTHON_LIBRARY=/path/to/python-lib
PYTHON_INCLUDE_DIR=/path/to/python/include/dir
```
* Build and install the project. For Visual Studio, run the INSTALL target. For Xcode, select the install target and hit run. For a Makefile build, run `make install`.