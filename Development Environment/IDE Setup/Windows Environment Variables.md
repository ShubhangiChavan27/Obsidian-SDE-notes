

#windows #environment-variables #dev-setup

## Core Concepts

- **PATH** is a list of folders. When you type a command name (e.g. `g++`) without a full path, Windows searches these folders **in order** and runs the first matching `.exe` it finds.
- **User variables** apply only to your account. **System variables** apply to all users on the machine and require admin rights to edit.
- PATH changes only apply to **new** terminal sessions — any terminal already open when you edit PATH keeps the old copy and won't see the update. Always open a fresh terminal to test.
- Order matters: if two folders on PATH both contain a tool with the same name, the one listed **earlier** wins.
[![[Environment variable.png]]]

---

## Default Windows System Paths (do not remove)

These are present by default and must stay on `C:` since Windows itself is installed there:

- `%SystemRoot%\system32`
- `%SystemRoot%`
- `%SystemRoot%\System32\Wbem`
- `%SYSTEMROOT%\System32\WindowsPowerShell\v1.0\`
- `%SYSTEMROOT%\System32\OpenSSH\`

---

## My Setup (living reference — update as tools are added)

|Variable|Value|Why|
|---|---|---|
|Path|`D:\Software\mingw32\bin`|MinGW — g++, gcc, gdb, mingw32-make|

---

## Verification Commands

Run these in a **new** terminal after any PATH edit:

```
g++ --version
gcc --version
```

To see **every** matching binary on PATH (useful when the wrong version keeps getting picked up):

```
where g++
```

`where` is the Windows equivalent of Linux's `which`. #linux 

---

## Common Failure Modes

### Tool not recognized (`'g++' is not recognized as an internal or external command`)

- Wrong or missing PATH entry — the folder doesn't contain the `.exe`, or was never added.
- Terminal was opened **before** the PATH edit — close and reopen it.

### Wrong version gets picked up

- Duplicate PATH entries pointing to different installs of the same tool.
- Fix by checking order with `where <tool>` and moving the correct folder higher in the list.

### Works in one terminal, not another

- PowerShell, CMD, and Git Bash can read/cache PATH differently.
- A shell profile (`.bashrc`, PowerShell `$PROFILE`) may be overriding PATH for that specific shell.

---

## Gotchas Specific to This Machine

- Dev tools are installed off the default `C:` location, on `D:\Software\...` — always double-check the drive letter when adding new PATH entries.
- Windows paths in **JSON** config files (e.g. VS Code's `tasks.json`) need backslashes escaped as `\\`. A single `\` either fails to parse or gets misread as an invalid escape sequence. See: [[VS Code Build and Debug Setup]]

---

## Related

- [[VS Code Build and Debug Setup]]
- [[MinGW installation]]
