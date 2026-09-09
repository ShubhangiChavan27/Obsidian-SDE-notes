A fast **build executor** — usually not written by hand. [[CMake]] generates Ninja files, and Ninja's whole design goal is speed on large codebases (faster than [[Make]] at parsing/scheduling the build graph).

Relationship: `CMakeLists.txt` → CMake generates → Ninja build files → Ninja executes → calls the compiler/assembler/linker.