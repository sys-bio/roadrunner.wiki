There several possibilities that we were playing with

# Rust

## Pros

* No performance tradeoffs as there is no runtime or GC.
* Guaranteed memory safety through language semantics (no performance tradeoff)
* Guaranteed thread safety without runtime

## Cons

* Compile time can be slower than C++
* Tooling is still being developed
* Foreign function interface can only use C bindings

## Experimenting

I was thinking of taking a part of the codebase that is relatively isolated like `source/C` and turning some of that into Rust.

## Build System

Rust has a very robust build infrastructure in `cargo`. It's cross platform and easy to set up. It can emit static libraries (`.lib`/`.a`), which will then be linked into rr by the C++ compiler.