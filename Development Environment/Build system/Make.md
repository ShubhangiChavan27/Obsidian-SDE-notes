
The original [[Build System|build system]]. 

You write a `Makefile` listing:
- **Targets** — what to build (e.g. the final executable)
- **Dependencies** — what each target depends on (source/object files)
- **Recipes** — the actual shell commands to run

Make checks file timestamps and only recompiles files that changed since the last build.

Direct successor to typing `g++` commands by hand — same steps, just automated and dependency-aware.

## Relationship to CMake

Make **executes** builds — it directly reads a `Makefile` and runs the compiler/linker commands. [[CMake]] doesn't compete with Make; it **generates** the `Makefile` for you from a simpler, cross-platform description. Not "CMake vs Make" — more like "CMake vs hand-writing Makefile yourself." See [[CMake]] for the full pipeline.

| Thing            | Role                                                             |
| ---------------- | ---------------------------------------------------------------- |
| `CMakeLists.txt` | config file — you write this                                     |
| CMake            | tool — reads that config, generates another config file Makefile |
| `Makefile`       | config file — CMake writes this for you                          |
| Make             | tool — reads that config, runs the actual `g++` commands         |
**`tasks.json`/`launch.json` [[json]] in VS Code are the same idea** — config files, not tools. VS Code reads them to know what commands to run.