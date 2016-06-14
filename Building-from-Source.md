# Before you begin
* Pre-compiled binaries are already available for [Anaconda](https://www.continuum.io/downloads) and roadrunner is included out-of-the-box with [Tellurium](http://tellurium.analogmachine.org/).
* Using these binaries is much easier than compiling Roadrunner yourself. Valid reasons for compiling yourself include:
  * You want to contribute to Roadrunner
  * You want to use the C++ or C API
  * You are running on an older/unsupported platform (but note in this case that the following instructions may not apply to you - you will need to possess the skills to get Roadrunner compiled on your own if you wish to run on an unsupported platform)
* In any case, note that compiling Roadrunner from source can take quite a while (expect to devote at least 1 day)

# Preliminaries
* You must be familiar with the following tools. This guide does not teach you how to use them. Refer to their respective manuals for more info.
  * Git
  * CMake (you can use any front-end but you must be familiar with how to use your front-end)
  * You should have enough experience with your target toolchain to know how to use it. For example, if you are building using Visual Studio, you should know how to use Visual Studio. Roadrunner supports three different build tools (Visual Studio, Xcode, and Makefiles).

# Building the dependencies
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
  * Install the project. For Visual Studio, run the INSTALL target. For Xcode, select the install target and hit run. For a Makefile build, run make.

# Building Roadrunner
* Navigate to `<root>/source` and run `git clone git@github.com:sys-bio/roadrunner.git`
* Create a directory `<root>/build/roadrunner` and run CMake with your desired generator and options. The generator should be the same as the one used for the dependencies. Select `<root>/source/roadrunner` as your source directory. Set the following options:
```
CMAKE_BUILD_TYPE=Release
CMAKE_INSTALL_PREFIX=<root>/install/roadrunner
LLVM_CONFIG_EXECUTABLE=/path/to/llvm-3.5.2/bin/llvm-config
THIRD_PARTY_INSTALL_FOLDER=<root>/install/roadrunner
RR_USE_CXX11=OFF
USE_TR1_CXX_NS=ON for Linux, OFF otherwise
```
* For the Python build on OS X, add the following options:
```
BUILD_PYTHON=ON
```