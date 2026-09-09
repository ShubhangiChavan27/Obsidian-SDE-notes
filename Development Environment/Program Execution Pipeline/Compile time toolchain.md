Every C++ program travels through several distinct programs before it actually runs. Each stage below is a separate tool on your machine - VS Code just runs them all for you with one click.

## The stages

1. **You write source code** (`main.cpp`) — human-readable, e.g. `int main() { ... }`.
2. **Preprocessor** — expands `#include` and `#define`, macros before real compiling starts. `#include <iostream>` literally copy-pastes the entire header's contents into your file.
    - Command to see this in isolation: `g++ -E hello.cpp -o hello.i`
    - Output: thousands of lines (all of `iostream`'s internals-try catch, if else, struct, templates,typedef), your code at the bottom.
3. **Compiler** — translates the expanded source into **assembly language** (`mov`, `call`, `subl`, `ADD`, `JMP` etc.). Still text, still somewhat readable, but all C++-level concepts (`int`, `if`, `std::cout`) are gone — replaced with raw instructions and memory moves.
    - Command: `g++ -S hello.cpp -o hello.s`
4. **Assembler** — turns assembly code into actual **machine code** (binary/hex only thing CPU understand), producing an **object file** (`.o`). Not human-readable at all — opening it shows binary/garbage in a text editor, with a few readable fragments (symbol names, section names like `.text`/`.data`, string literals).
    - Command: `g++ -c hello.cpp -o hello.o`
    - Correction to remember: assembler converts _assembly code→ machine code_, not "executable → machine code."
5. **Linker** — combines all `.o` files (+ library code, e.g. the C++ standard library) into **one executable** (combines multiple object files + libraries → one executable). This is the step that resolves function calls across files, and where "undefined reference" errors come from if something is declared but never defined.
    - Command: `g++ hello.o -o hello.exe`
6. **Loader** (part of the OS) — when you run the executable(you double-click the `.exe` (or run `./a.out`)), the OS loader copies it into RAM and sets up the process (stack, heap, etc.).
7. **CPU executes it** — instructions run one by one. This is "the program running."

Normally `g++ hello.cpp -o hello.exe` does steps 2–5 silently in one command.

![[Compiler toolchain.png]]
**Compilation Stages:**

| Stage             | Command                       | Input                   | Output      | Purpose                                                               |
| ----------------- | ----------------------------- | ----------------------- | ----------- | --------------------------------------------------------------------- |
| **Preprocessing** | `g++ -E hello.cpp -o hello.i` | `hello.cpp`             | `hello.i`   | Expands `#include`, macros, and conditional compilation directives    |
| **Compilation**   | `g++ -S hello.cpp -o hello.s` | `hello.cpp`             | `hello.s`   | Converts preprocessed C++ code into **Assembly code**                 |
| **Assembly**      | `g++ -c hello.cpp -o hello.o` | `hello.cpp`             | `hello.o`   | Converts Assembly code into **machine code (object file)**            |
| **Linking**       | `g++ hello.cpp -o hello.exe`  | Object code + libraries | `hello.exe` | Combines object code with required libraries to create the executable |
**Important:** Last command, `g++ hello.cpp -o hello.exe`, performs **whole compilation pipeline automatically** rather than requiring you to manually run each stage.

![[Compile time toolchain.png]]
## See also

- [[Build System]] — automates re-running steps 3–5 across many files, only rebuilding what changed
- [[Gdb]] — pauses and inspects the program while step 7 is happening

## Issues encountered

- Opening `.i` or `.o` files in a text editor can trigger IntelliSense "errors" or even corrupt the file (editor autosave rewriting a binary file) — don't open `.o` files in an editor; just recompile if something looks broken.