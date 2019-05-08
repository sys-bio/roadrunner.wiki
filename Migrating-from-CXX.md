There several possibilities that we were playing with

# Rust

## Pros

* No performance tradeoffs as there is no runtime or GC.
* Guaranteed memory safety through language semantics (no performance tradeoff)
* Guaranteed thread safety without runtime, meaning that we can safely make roadrunner faster!
* Eliminates null pointer deferences and integer over/underflow
* No more CMake or crazy link-time errors, and great dependency management thanks to `cargo`
* Get inlining from CRTP for free (compiler optimization)

## Cons

* Compile time can be slower than C++
* Tooling (IDE plug-ins, compile times) going strong, but room for improvement
* Safe LLVM bindings are still being developed
* Foreign function interface can only use C bindings

## Migration Plan

EDIT: I have a new idea about getting rid of SWIG using the cpython library in Rust and using procedural macros to automatically generate bindings and hopefully automatically generate the python module loader. Basically, you use procedural attribute macros to generate Python code thinly wrapping the Rust code, like so

```rust
#[python]
fn count_doubles(val: &str) -> u64 {
    let mut total = 0u64;

    for (c1, c2) in val.chars().zip(val.chars().skip(1)) {
        if c1 == c2 {
            total += 1;
        }
    }

    total
}

// The attribute macro will generate this:
/*
fn Pycount_doubles(_py: Python, val: &str) -> PyResult<u64> {
    let mut total = 0u64;

    for (c1, c2) in val.chars().zip(val.chars().skip(1)) {
        if c1 == c2 {
            total += 1;
        }
    }

    Ok(total)
}
*/
```

This takes out most of the busy work of creating wrappings and in the cases where you do need some specific Python optimizations, then they can do it by hand.

---

I was thinking of taking a part of the codebase that is relatively isolated like `source/C` and turning some of that into Rust. Because nobody ever touches or uses it, it shouldn't cause development headaches.

We'll see how much of a headache it is to wrap the C++ in C and vice-versa. With something like StringListContainer, we could just replace the entire class with C calls to the Rust class and treat it as an ADT.

One thing to note, it may be difficult migrating classes that inherit (e.g. GillespieIntegrator from Integrator) because C++ classifies these as non-POD (plain old data) types, meaning that their layout is less defined. We could copy the data into a POD type, so that it can be passed across the FFI barrier, but this is makes it costly to use FFI. Of course, this cost will be removed entirely if the entire class is transitioned to Rust.

Once we're confident in the build/link system, we can start on a bigger module. I think the best candidate long term is to replace the `LLVMExecutableModel` with a `RustExecutableModel`. The Rust implementation would also use LLVM, just through calls to the LLVM-C bindings.

One paint point might be using the llvm-sys bindings because they are largely unsafe. If no one makes safe bindings soon, we can just migrate to the unsafe bindings, and if stuff breaks, then it's not Rust's fault. We can hopefully add some safe abstractions in as needed

## Build System

Rust has a very robust build infrastructure in `cargo`. It's cross platform and easy to set up. It can emit static libraries (`.lib`/`.a`), which will then be linked into rr by the C++ compiler.

### Timing Passes

You can time the nightly compiler by passing in `-Z time-passes`

### Faster Linking

Cargo ships with the LLVM linking infrastructure `lld` and its Windows variant `lld-link`. You can use this by adding it to your user's `.cargo/config` file, assuming that `x86_64-pc-windows-msvc` was your triple. Remember the `pc` part!

```toml
[target.x86_64-pc-windows-msvc]
linker = "C:\\path\\to\\lld-link"
```

A small test compiling `llvm-sys` with examples shortened build time from 5 min to 4 min.

Compiling Inkwell with examples takes 7 min using `lld-link`

## LLVM Bindings

The Rust project itself has yet to expose their LLVM bindings, but the iron-llvm project looks like it works, at least for kaleidoscope, which has a JIT compiler. We could try to make a `RustExectuableModel` that uses its LLVM-bindings, and that would be most of the work of migrating roadrunner, honestly.

### `llvm-sys`

I had to make cargo link to `msvcrtd.lib` when building debug (haven't tried release mode yet). I did that by adding this to the build.rs

```rust
println!("cargo:rustc-link-lib={}", "msvcrtd");
```