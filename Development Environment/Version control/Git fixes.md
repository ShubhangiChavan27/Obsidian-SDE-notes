---
tags:
  - git
  - obsidian
  - windows
  - troubleshooting
date: 2026-12-24
---
# Git Fixes for Obsidian Vault (Windows)

## 1. Quick Push Workflow
```powershell
git add -A
git commit -m "Update notes"
git push
````

## 2. Common Errors & Fixes

### LF / CRLF Warning

> `warning: in the working copy of '...', LF will be replaced by CRLF`
>   

- **Why:** Windows uses CRLF, Obsidian uses LF. Harmless, just noisy.
    
- **Fix (this repo only):**
    
    ```powershell
    git config core.autocrlf false
    ```
    

### Filename Too Long (`MAX_PATH` 260-char limit)

> `error: open("..."): Filename too long`
> `fatal: adding files failed`
>   

- **Why:** Deeply nested folders + long note names hit Windows' 260-character limit. `git add -A` aborts without staging anything.
    
- **Fix:**
    
    ```powershell
    git config --global core.longpaths true
    ```
    
- **Best practice:** Keep folder/note names concise so Explorer and `obsidian-git` don't trip on them either.
    

### No Upstream Branch on `git push`

> `fatal: The current branch main has no upstream branch.`

- **Fix (one-time link):**
    
    ```powershell
    git push --set-upstream origin main
    ```
    
- **Optional (auto-link future branches):**
    
    ```powershell
    git config --global push.autoSetupRemote true
    ```
    

## 3. Useful Checks

- Check remote URL: `git remote -v`
    
- Check repo status: `git status`
    
- View changes on GitHub: Open repo → **Commits** → click the latest commit message.