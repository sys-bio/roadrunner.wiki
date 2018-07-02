This guide assumes basic familiarity with git and command line. Please consult other tutorials if you need more information on these tools.

# Other ways to obtain the software

* Unless you want to contribute to RoadRunner's development, you may wish to take the easier option of simply installing via PyPI:

```
pip install libroadrunner
```

# Preliminaries
* This guide assumes familiarity with the following tools:
  * Git
  * CMake (you can use any front-end, e.g. GUI or console)
    * If you are not familiar with CMake, check out [our intro to CMake](https://github.com/sys-bio/roadrunner/wiki/CMake-Intro)
  * Since these instructions are platform-generic, you should have experience with your target toolchain. For example, if you are building using Visual Studio, you should know how to build the "INSTALL" target. Roadrunner supports three different toolchains (Visual Studio, Xcode, and Makefiles).

# Visual Studio Requirements
* You must have the message compiler `mc.exe` somewhere on your system. It is most likely under `C:\Program Files (x86)\Windows Kits`, so do a search there and be prepared to use the file path to that executable when building dependencies.

# Common Errors
* If you get error `LNK 2038: mismatch detected for '_ITERATOR_DEBUG_LEVEL'...` it's probably because one of the projects was built in Debug mode, and another in Release mode. You probably want everything on Release mode. They have different implementations of STL structures, so they are incompatible.

# RR directory

You will want to create a directory to house the entire roadrunner build, including not just this repo but also the libroadrunner-deps repo and LLVM. You should start by creating this file structure somewhere not admin-locked

```
<prefix>
├── build
│   ├── llvm
│   ├── libroadrunner-deps
│   └── roadrunner
├── install
│   ├── llvm
│   └── roadrunner
└── source
    ├── llvm
    ├── libroadrunner-deps
    └── roadrunner
```

`<prefix>` is the path to the folder that you put all of this in. We will refer back to it when needed.

## Cloning the repositories
There are three repositories: roadrunner, libroadrunner-deps, and llvm. Each of these should live in their respective folders under `<prefix>/source`. For now there will be nothing under `build` or `install`. Later we will put the CMake generated build files in `build`, and after compiling some components will be installed to `install`.

If you don't know how to clone a repository from Github, now is a perfect time to learn. [Here](http://students.washington.edu/uwigem/18sp/documents/Drylab%20Unix-Shell-SSH-Git.pdf) is a good introduction to command line and Git

# Building libroadrunner's dependencies
* Roadrunner has two sets of dependencies: LLVM and non-LLVM. LLVM can be built via a single CMake script. We also provide a single CMake script for building the rest of the dependencies.
## LLVM
  * Right now, only **an edited version of LLVM 3.5.2** is supported. There are just a few small fixes to the LLVM source to get it to compile on Visual Studio greater than 2013. You can either [download it here](http://students.washington.edu/andrewhu/llvm-edit-3.5.2.zip) or you can read about the three lines of changes in [this issue (460)](https://github.com/sys-bio/roadrunner/issues/460)
  * First, make sure that you have an up-to date version of CMake that has generators that correspond to the development 
environment that you will be using. For example, if you use Visual Studio 2017, you will need CMake at least above 3.0
    * Fun note: If you do need to install a newer version of CMake, it won't uninstall the older version, so make sure you're not just using the old version again.
  * Make sure that you are using the same generators and compilers for all of the build process
  * (We recommend using CMake to do an out-of-source build of LLVM. Install it to a non-system-wide directory. The Roadrunner team never uses Autotools to compile LLVM.)
  * In CMake, change the `CMAKE_INSTALL_PREFIX` to `<prefix>/install/llvm`
  * After you have generated the build files for LLVM, build the `INSTALL` project.
  * Once it is finished compiling, check `<prefix>/install/llvm/bin` and verify that `llvm-config` is there
### Checklist
- [ ] `CMAKE_INSTALL_PREFIX` set to `<prefix>/install/llvm`
## Non-LLVM
  * All dependencies other than LLVM are hosted in their own repository: https://github.com/sys-bio/libroadrunner-deps
  * Create a directory for storing Roadrunner files. This directory will be referred to as `<root>` hereafter.
  * Create a directory `<root>/source` and run `git clone git@github.com:sys-bio/libroadrunner-deps.git` within this directory
  * Create a directory `<root>/build/libroadrunner-deps` and change to this directory
  * Run CMake with your desired generator and options. Select `<root>/source/libroadrunner-deps` as your source directory. Valid generates are Visual Studio 2015 64- or 32-bit, Xcode, and Unix Makefiles. Refer to the CMake manual on how to set options. The required options are as follows:
```
CMAKE_BUILD_TYPE=Release
CMAKE_INSTALL_PREFIX=<root>/install/roadrunner
```
  * If you are on Windows, you **will need to pass in the path to your `mc.exe`** You can find it under `C:\Program Files(x86)\Windows Kits\` in one of the directories. Try searching, and you should find it.
```
CMAKE_MC_COMPILER=C:/Program Files (x86)/Windows Kits/[SOME OS NUMBER]/bin/x64/mc.exe
```
  * Build and install the project. For Visual Studio, run the INSTALL target. For Xcode, select the install target and hit run. For a Makefile build, run `make install`.

### Checklist
- [ ] `LLVM_CONFIG` set to the appropriate path (see above)
- [ ] `CMAKE_INSTALL_PREFIX` set to `<prefix>/install/roadrunner`
- [ ] `CMAKE_BUILD_TYPE` set to Release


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
   * To find the llvm-config executable, it may be in `C:\tmp\llvm-3.5.2\llvm-3.5.2.src\bin\Release\bin`

### Checklist
- [ ] `THIRD_PARTY_INSTALL` set to `<prefix>/install/roadrunner`
### Building Python
* To build the Python wrapper, add the following options. These paths will, in general, be different across systems. Therefore, please make note of how your specific Python installation is configured and substitute the appropriate paths for the interpreter, library, and include directory below. If you are using Python3, this information may be easily obtained from the [sysconfig](https://docs.python.org/3/library/sysconfig.html) module.
* Note that each of the Python paths **must be linked to the same installation**, even if they are both 2.7 or 3.4, if you have multiple Python installations, please verify that these paths have the same prefix.
* You will also have to install the SWIG executable and link to it in CMake
```
BUILD_PYTHON=ON
PYTHON_EXECUTABLE=/path/to/python-interp
PYTHON_LIBRARY=/path/to/python-lib
PYTHON_INCLUDE_DIR=/path/to/python/include/dir
```
* Build and install the project. For Visual Studio, run the INSTALL target. For Xcode, select the install target and hit run. For a Makefile build, run `make install`.
* You can verify that your `roadrunner.py` and `_roadrunner.pyd` were correctly compiled, using a pre-built Spyder for Tellurium distribution. If you look in the Tellurium install directory under, `python-2.7.13.amd64/Lib/site-packages/roadrunner`, you should find those two files. Save a copy of them, and copy your compiled versions into that directory. If you start Tellurium, and can run a model fine, then you have correctly built the Python wrapper.

### Tests

If you want to run the tests, make sure that you have `BUILD_TESTS` and `BUILD_TEST_TOOLS` on in CMake. You'll be looking for an executable called `run_test_suite`. If you forget to turn on `BUILD_TESTS` it will build the executable, but complain at run time.

If you want to debug it, you have to build LLVM and dependencies in Debug settings, too.

If you don't have a roadrunner.conf file, you can still run the tests, just set the appropriate command line arguments shown.

I'm going to write down the arguments like by the end of today, bug me if they're not here lol

You may need to download newer versions of the libsbml test suite, since they haven't been updated in a while. You can find them at sbml.org (which is down for the time being but should be up shortly), and they will replace `models/sbml-test-suite/cases/semantic`

Make sure that you are installing the newly built files before debugging! If Visual Studio tells you that roadrunner or another project is out of date before debugging and you just click build, then it won't install it :(