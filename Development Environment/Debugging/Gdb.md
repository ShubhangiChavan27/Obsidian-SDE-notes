GNU Debugger — attaches to a running executable and lets you pause, step through, and inspect it. Requires the executable to be compiled with debug symbols (`-g`), see [[Debugging]].

## Basic workflow (practiced on hello.cpp)

Build with debug symbols:

```
g++ -g hello.cpp -o hello_debug.exe
```

Start gdb on it:

```
gdb hello_debug.exe
```

Inside the `(gdb)` prompt:

|Command|What it does|
|---|---|
|`break main`|Set a [[Breakpoints\|breakpoint]] at `main()`|
|`run`|Start the program; it pauses at the breakpoint|
|`next`|Execute the current line, pause on the next one|
|`print x`|Show the live value of variable `x`|
|`continue`|Resume running to completion (or next breakpoint)|

## Real session output

```
Breakpoint 1, main () at hello.cpp:4
4           int x = 5;
(gdb) next
5           std::cout << "Value: " << x << std::endl;
(gdb) print x
$1 = 5
(gdb) continue
Continuing.
Value: 5
[Inferior 1 (process 1180) exited normally]
```

`Breakpoint 1, main () at hello.cpp:4` proves the debug symbols worked — GDB paused at the actual source line, not a raw memory address.

`(gdb) run`
`Starting program: D:\IDE\My Workspace\LogicBuilding/hello_debug.exe`

## Exiting gdb

```
(gdb) quit
```

or `q`. If a program is still running/paused, gdb asks to confirm killing it — type `y`.

`Practice Path : D:\IDE\My Workspace\LogicBuilding hello.cpp`  [[vscode]]
## Note: state resets after the program exits

Once `continue` lets the program run to completion (`[Inferior 1 ... exited normally]`), the program is gone — no memory, no stack frame, no local variables.

- `print x` afterward → `No symbol "x" in current context` (x only exists while paused inside a running `main()`)
- `continue` afterward → `The program is not being run`
- `break` with no argument still works even with nothing running — it just marks a line for _next time_.

Fix: run `run` again to start a fresh execution. A breakpoint can also be set directly with a file:line, without needing to already be paused there: `break hello.cpp:5`.

## To try next

- Set two breakpoints and observe `continue` stopping at the next one instead of running to the end.
- Deliberately introduce a bug (e.g. uninitialized variable) and catch it with GDB.