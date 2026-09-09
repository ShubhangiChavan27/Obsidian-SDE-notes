The chain of function calls that led to the current line of execution.

Example: if `main()` called `processOrder()`, which called `validateInput()`, and you're currently paused inside `validateInput()`, the call stack shows all three, in order — telling you exactly how execution arrived where it is.

Useful in [[Gdb]] once paused at a [[Breakpoints|breakpoint]] — lets you trace backward through nested function calls instead of guessing which path the program took.