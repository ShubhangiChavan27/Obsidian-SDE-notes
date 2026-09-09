
- Compiler flags (`-E`, `-S`, `-c`, `-g`, `-O2`, etc.) are things you pass to `g++` _on the command line_, so they sit naturally next to `Terminal` under `CLI`, rather than under `IDE Setup`.

- Reasoning: `Terminal.md` teaches _how to run commands_ (cd, dir, run an executable), and `Compiler Flags.md` teaches _what extra switches you can pass_ when the command you're running happens to be `g++`. Same category of knowledge — command-line usage — just one layer more specific. Keeping them together also means when you look up "how do I run something with a flag," you're in one folder instead of jumping between IDE Setup and CLI.

- One nuance: if `Compiler Flags.md` ever grows to cover _linker_ flags or _CMake_ flags too (not just raw `g++` flags), you might eventually want to split it into `Compiler Flags.md` (CLI folder) and `CMake Flags.md` (Build System folder) — but for now, one note under CLI is the right call.