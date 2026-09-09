
A build system automates running the compiler, assembler, and linker across many source files — and rebuilds only what actually changed.
`Build = Automation`
## Why it's needed

- A real project isn't one file — it's dozens or hundreds. If you had to manually type `g++ -c file1.cpp`, `g++ -c file2.cpp` ... then link them all, every single time you changed one line, that's unworkable. 
- With one file, you can type the [[Compile time toolchain|compiler commands]] by hand. With dozens or hundreds of files, that's unworkable — every time you change one line, you don't want to recompile everything from scratch. 
- A **build system's job is to automate running the compiler+assembler+linker across many files, and only rebuild what actually changed.**


## What it does

- Reads a **configuration file** that lists your files and how they depend on each other (e.g. `CMakeLists.txt`, `Makefile`).
- Checks what changed since the last build (timestamps, hashes).
- Re-runs the compiler only on changed files, then re-links.

## Configuration file vs. build system

- **Build system** = the tool/process that actually runs compiler + linker steps.
- **Configuration file** = the input that tells the build system _how_ to do that — which files to compile, which flags to use, where libraries live. (like `CMakeLists.txt`, or your `tasks.json`)
- Config = instructions. Build system = the thing that executes those instructions.

## Tools

- [[Make]]
- [[CMake]]
- [[Ninja]]