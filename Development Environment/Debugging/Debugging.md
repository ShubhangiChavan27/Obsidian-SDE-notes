
- Once you have a working executable, sometimes it crashes or gives wrong output and you need to see _what the program is doing while it's running_ — not just its final output. That's debugging.
- Debugging is inspecting what a program is actually doing _while it runs_ — not just reading its final output — when it crashes or gives wrong results.
## Requirement: debug symbols

For any of this(breakpoint, call stack, watch variable) to work, the executable needs **debug symbols** — extra info (variable names, line numbers) compiled in with a flag like `-g`. 
This is why "Debug" vs "Release" builds differ:

- **Debug build** — keeps symbols (-g), skips optimizations, so a debugger([[gdb]]) can map machine instructions back to source lines.
- **Release build** — strips symbols for a smaller/faster binary.

## Core tools/concepts

- [[Gdb]] — the debugger program itself
- [[Breakpoints]] — pause execution at a chosen line
- [[Call Stack]] — the chain of function calls that led to the current line
- [[Watch Variables]] — get alerted when a specific variable's value changes

## Note

- Your [[json]] `tasks.json` / `launch.json` in VS Code are just config files that tell VS Code _how_ to invoke the [[Build System]] and _how_ to invoke [[GDB]] — VS Code itself doesn't compile or debug anything; it's a friendly wrapper around these command-line tools.
- `launch.json` in VS Code is just a config file telling VS Code how to invoke GDB — VS Code itself doesn't debug anything, it wraps the command-line tool.