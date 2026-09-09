# MinGW Installation & Windows PATH Setup

#cpp #windows #mingw #environment-variables

## Background: Default Windows System Paths

These folders are already present in the system `Path` variable by default and should **stay on `C:`** because Windows itself is installed there — don't touch or move these:

- `%SystemRoot%\system32`
- `%SystemRoot%`
- `%SystemRoot%\System32\Wbem`
- `%SYSTEMROOT%\System32\WindowsPowerShell\v1.0\`
- `%SYSTEMROOT%\System32\OpenSSH\`


---

## Adding MinGW to PATH

Compiler installed at:

```
D:\Software\mingw32\bin
```

Adding this folder to `Path` tells Windows where to find `g++`, `gcc`, and related tools — regardless of which directory a terminal session is currently in.

### Steps

1. Open **Environment Variables** (Windows Search → "Edit the system environment variables" → Environment Variables button).
2. Under **System variables** (or **User variables**), select `Path` → **Edit**.
3. **New** → add `D:\Software\mingw32\bin`.
4. OK out of all dialogs, then **open a new terminal** (existing terminals won't pick up the change).
5. Verify: `g++ --version` — should print the GCC version if PATH is correct.

---

## Troubleshooting

 1. `ls` / `list` not recognized Expected — not a bug. `ls` is a Linux/bash command; it doesn't exist in Windows Command Prompt. **Fix:** use `dir` to list the contents of the current folder in CMD. #linux
2. `g++` / `gcc` not recognized This is the real problem — it means Windows can't find the MinGW compiler binaries.
![[gcc command.png]]

**Diagnose:** open the MinGW `bin` folder and confirm these files actually exist there:

- `g++.exe`
- `gcc.exe`
- `gdb.exe`
- `mingw32-make.exe`

If they're missing from the folder you added to PATH, you pointed PATH at the **wrong folder** — find the folder that actually contains these `.exe` files and use that path instead.
![[gcc bin.png]]

**Fix PATH:**

1. Open Environment Variables.
2. Edit the `Path` variable, correct the MinGW entry to the right `bin` folder.
3. Open a **new** terminal window (required — PATH changes don't apply to already-open terminals).
4. Run `g++ --version` — if it prints the GCC version, PATH is now correct.

---

## Quick Diagnostic Checklist

- [ ] `ls` not working in CMD? → Not a bug, use `dir` instead.
- [ ] `g++`/`gcc` not recognized? → Check PATH points to the exact folder containing `g++.exe`, `gcc.exe`, `gdb.exe`, `mingw32-make.exe`.
- [ ] Just edited PATH but still not working? → Close and reopen the terminal — PATH changes don't apply retroactively.
- [ ] `g++ --version` prints a version? → PATH is correctly configured.

---

## Related

- See also: [[VS Code Build and Debug Setup]] for the follow-up issue once the compiler is found but the wrong one (gcc vs g++) gets used for linking.
- Related:
- [[VS Code Build and Debug Setup]]
- [[Windows Environment Variables]]
- [[Compile time toolchain]]