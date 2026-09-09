
#linux #bash #cli #interview-prep #dev-setup

Reference for Linux/bash commands — includes both the Windows-CMD/PowerShell equivalents and extra commands commonly asked about in technical interviews (file permissions, process management, text search, piping).

---
## Basics (overlap with PowerShell)

|Task|Bash|Notes|
|---|---|---|
|Show current folder|`pwd`|Print working directory|
|List files/folders|`ls`|`ls -l` for details, `ls -a` to include hidden files|
|Enter a folder|`cd FolderName`|Same as Windows|
|Go back one folder|`cd ..`|Parent directory|
|Go to home directory|`cd ~` or `cd`|No argument also goes home|
|Create folder|`mkdir FolderName`|`mkdir -p a/b/c` creates nested folders in one go|
|Display file contents|`cat file`|`less file` for paging through large files|
|Run executable|`./program`|Needs `./` prefix even in current directory (unlike Windows)|

---

## Where Bash Actually Differs from CMD/PowerShell

| Task                       | Bash               | CMD/PowerShell equivalent                                |
| -------------------------- | ------------------ | -------------------------------------------------------- |
| Show PATH                  | `echo $PATH`       | `echo %PATH%` / `echo $env:Path` No `%` wrapper like CMD |
| Set env variable (session) | `export VAR=value` | `set VAR=value` / `$env:VAR="value"`                     |
| Delete file                | `rm file`          | `del file`                                               |
| Delete folder              | `rm -rf folder`    | `rmdir /s folder`                                        |
| Copy file                  | `cp source dest`   | `copy source dest`                                       |
| Move/rename                | `mv source dest`   | `move` / `ren` (move/rename)                             |
| File permissions           | `chmod +x file`    | No direct Windows equivalent                             |
| Ownership                  | `chown user file`  | No direct Windows equivalent                             |
| Find binary location       | `which g++`        | `where g++`                                              |

---

## Commonly Asked in Interviews

### File permissions

```
ls -l file
chmod 755 file       # rwxr-xr-x
chmod +x script.sh   # add execute permission
```

- Permission triplet order: **owner, group, others**. Each is read (4) + write (2) + execute (1).
- `755` = owner: rwx, group: r-x, others: r-x.

### Piping & redirection

```
command1 | command2   # pipe output of command1 into command2
command > file         # redirect output to file (overwrite)
command >> file        # redirect output to file (append)
command < file          # use file as input
```

### Searching text — `grep`

```
grep "pattern" file
grep -r "pattern" folder/     # recursive search
grep -i "pattern" file         # case-insensitive
grep -n "pattern" file         # show line numbers
```

### Finding files — `find`

```
find . -name "*.cpp"           # find all .cpp files from current dir
find . -type f -mtime -1        # files modified in last 1 day
```

### Process management

```
ps aux              # list running processes
top                  # live process monitor
kill PID             # terminate a process by PID
kill -9 PID           # force kill
```

### Disk & memory

```
df -h        # disk space, human-readable
du -sh folder/  # size of a folder
free -h       # memory usage
```

### Combining commands

```
command1 && command2   # run command2 only if command1 succeeds
command1 ; command2      # run command2 regardless
command1 || command2      # run command2 only if command1 fails
```

---

## Notes

- Bash is case-sensitive for both commands and filenames — unlike Windows.
- `./` prefix is required to run an executable in the current directory (`ls` alone won't find it via PATH the way Windows does).
- Relevant if working in **WSL**, **Git Bash**, or deploying to a Linux server — likely to come up given [[Telecom simulator]] uses CMake/multithreading tooling that assumes Linux-like conventions.

---

## Related

- [[Terminal Commands]]
- [[Windows Environment Variables]]
- [[MinGW installation]]
- [[VS Code Build and Debug Setup]]