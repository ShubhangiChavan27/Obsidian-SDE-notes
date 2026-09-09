A command-line **interpreter** — the actual program (Bash, Zsh, PowerShell) that translates your typed commands into actions. Sits between the [[Terminal Basics|terminal]] and the [[Kernel]].

Important distinction: the terminal itself doesn't understand commands — it just accepts input and displays output. The shell is what actually interprets them.

## What happens when you press Enter

1. Shell interprets the command you typed
2. Checks the syntax
3. Converts it into a system call the [[Kernel|kernel]] understands
4. Sends the request to the kernel
5. If invalid → shows an error. If valid → shows the result, then a new prompt

## Common shells

| Shell | Known for                                                            |
| ----- | -------------------------------------------------------------------- |
| Bash  | Most widely used on Linux, default on most distros, strong scripting |
| Zsh   | Customization, better autocomplete, plugin support                   |
| Fish  | Syntax highlighting, autosuggestions, easy config                    |
| Ksh   | Scripting-optimized Unix shell                                       |
| Tcsh  | C Shell with command history/editing                                 |

Default shell varies by Linux distro (commonly Bash, some default to Zsh).

## Related

- [[Terminal Basics]]
- [[Kernel]]
- [[Terminal-Shell-Kernel Flow]]
- [[Linux Bash Commands]]