How one typed command actually travels through the system.

1. You type a command in the [[Terminal Basics|terminal]]
2. Terminal forwards the raw input to the [[Shell|shell]] — it doesn't interpret anything itself
3. Shell checks the syntax and converts it into a system call
4. Request is passed to the [[Kernel|kernel]]
5. Kernel talks to hardware through device drivers
6. Result flows back up through the shell, printed by the terminal

Each layer only knows about the one next to it — same layered idea as [[Compile time toolchain|compiling and running a program]] (source → preprocessor → compiler → ... → CPU). Neither the terminal nor the shell needs to know anything about _how_ the kernel talks to hardware, same way the linker doesn't need to know how the OS loader works.