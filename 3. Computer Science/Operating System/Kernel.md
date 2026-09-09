The core of the operating system — manages hardware and system resources directly, and executes the commands passed down by the [[Shell|shell]].

Software applications (Apps) don't talk to the kernel directly — they go through **OS libraries** (functions like `read()`/`write()`), which then call into the kernel. The kernel reaches actual hardware through **device drivers**.
![[Kernel - OS.png]]
## Main responsibilities

- **Memory management** — allocates/frees RAM, managing virtual memory, avoids conflicts between processes i.e. handling memory protection and sharing
- **CPU (process) scheduling** — decides which process runs when, switches between them
- **Device management** — talks to hardware via device drivers, handles interrupts
- **File system management** — organizes storage on disk, and providing a file system interface to applications 
- **Security and Access Control** - handles permissions like user permissions and authentication
- **I/O handling** — moves data between input and output devices via device deriver

![](https://www.geeksforgeeks.org/operating-systems/what-is-terminal-console-shell-and-kernel/)![[Kernel or OS functions.png]]

## Working of the Kernel

- Kernel: first part of OS loaded into memory during boot, by bootloader. Stays resident entire runtime.
- It runs in **privileged kernel mode**, separate from **user mode** where applications run — apps can't directly touch hardware or critical resources.
- When an app needs something (file I/O, memory, a new process), it makes a **system call** (a software interrupt). This forces a switch from user mode to kernel mode.![[User mode process quiz.png]]
- The kernel executes the requested operation on the app's behalf.
- On completion, it returns the result (or an error) back to user space, and switches back to user mode.
- The scheduler performs **context switching** — swapping which process/thread has the CPU — which is what makes multitasking possible on a single CPU core.

Example: it connects back to your [[Gdb|GDB]]: when GDB sets a [[breakpoint]] and pauses your program, that pause itself relies on this same mechanism — GDB (running in user mode, as a separate process) asks the kernel to stop _your_ process at a specific instruction. That's part of why a debugger can inspect another running program at all — it's not magic, it's the kernel mediating between two user-mode processes.
## Related

- [[Shell]]
- [[Terminal-Shell-Kernel Flow]]