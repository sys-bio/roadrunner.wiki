# Before you begin
* Pre-compiled binaries are already available for [Anaconda](https://www.continuum.io/downloads) and roadrunner is included out-of-the-box with [Tellurium](http://tellurium.analogmachine.org/).
* Using these binaries is much easier than compiling Roadrunner yourself. Valid reasons for compiling yourself include:
  * You want to contribute to Roadrunner
  * You want to use the C++ or C API
  * You are running on an older/unsupported platform (but note in this case that the following instructions may not apply to you - you will need to possess the skills to get Roadrunner compiled on your own if you wish to run on an unsupported platform)
* In any case, note that compiling Roadrunner from source can take quite a while (expect to devote at least 1 day)

# Dependencies
* Roadrunner has two sets of dependencies: LLVM and non-LLVM
* LLVM
  * For instructions on downloading and compiling LLVM, refer to the [LLVM release page](http://llvm.org/releases/download.html#3.5.2). Make sure you download and compile LLVM 3.5.2. **Note that ONLY VERSION 3.5.2 is supported.**
  * (We recommend using CMake to do an out-of-source build of LLVM. Install it to a non-system-wide directory. The Roadrunner team never uses Autotools to compile LLVM.)
* Non-LLVM
  * All dependencies other than LLVM are hosted in their own repository: https://github.com/sys-bio/libroadrunner-deps