A line marked in advance where a running program will pause automatically once execution reaches it, so you can inspect state before continuing.
or
A line you mark in advance; the program runs normally until it hits that line, then freezes so you can look around.

In [[Gdb]]: `break main` sets a breakpoint at the start of `main()`. `run` then executes normally until it hits that line.

Once paused at a breakpoint, you can:

- Step line by line (`next`)
- Check a variable's value (`print x`) — see [[Watch Variables]]
- See how you got there — see [[Call Stack]]
- Resume (`continue`) — runs until the next breakpoint or program end