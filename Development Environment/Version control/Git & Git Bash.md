
> [!summary] Goal  
> Quick revision notes for using Git from Git Bash, especially for maintaining an Obsidian vault on GitHub.

---

# 1. Git Mental Model

Think of Git as:

```text
Working Directory
       ↓
    git add
       ↓
Staging Area
       ↓
  git commit
       ↓
 Local Repository
       ↓
  git push
       ↓
    GitHub
```

### Three important areas

|Area|Meaning|
|---|---|
|Working Directory|Files I am currently editing|
|Staging Area|Changes selected for the next commit|
|Local Repository|Commits stored on my computer|
|Remote Repository|Repository stored on GitHub|

---

# 2. Git vs GitHub

### Git

Version-control system installed on my computer.

```text
Git → tracks changes locally
```

### GitHub

Online hosting service for Git repositories.

```text
GitHub → stores/shares my Git repository online
```

Git can work without GitHub.

---

# 3. Git Bash Basics

Git Bash provides a terminal where I can use Git commands and common Unix commands.

### Check Git installation

```bash
git --version
```

### Show current directory

```bash
pwd
```

### List files

```bash
ls
```

### Change directory

```bash
cd folder-name
```

### Go back one directory

```bash
cd ..
```

### Clear terminal

```bash
clear
```

### Create a folder

```bash
mkdir folder-name
```

### Create a file

```bash
touch file.md
```

---

# 4. Create a Git Repository

Go inside the project/vault folder:

```bash
cd "D:/Obsidian/My Brain"
```

Initialize Git:

```bash
git init
```

This creates a hidden:

```text
.git
```

directory.

> [!important]  
> `.git` contains Git's repository information. Do not delete it unless I intentionally want to remove Git tracking from the folder.

---

# 5. Check Repository Status

The most useful Git command:

```bash
git status
```

It tells me:

- current branch
    
- modified files
    
- untracked files
    
- staged files
    
- whether everything is committed
    

Example:

```text
On branch main

Changes not staged for commit:
  modified: DSA/Backtracking.md
```

---

# 6. Git Branch

Check current branches:

```bash
git branch
```

The `*` shows the current branch.

Example:

```text
* main
```

### Rename current branch to main

```bash
git branch -M main
```

> [!note]  
> If there are no commits yet, `git branch` may show nothing even though the terminal displays `(main)`. A branch reference is normally created once a commit exists.

---

# 7. Git Add

Git does not automatically include every changed file in a commit.

### Add one file

```bash
git add filename.md
```

### Add a folder

```bash
git add DSA/
```

### Add everything

```bash
git add .
```

Then check:

```bash
git status
```

The files should appear under:

```text
Changes to be committed
```

---

# 8. Git Commit

A commit creates a snapshot of staged changes.

```bash
git commit -m "Initial SDE preparation notes"
```

Good commit messages describe what changed.

Examples:

```bash
git commit -m "Added binary search notes"
```

```bash
git commit -m "Added generate parentheses dry run"
```

```bash
git commit -m "Updated OS interview notes"
```

### Commit workflow

```bash
git add .
git commit -m "Updated DSA notes"
```

---

# 9. Git Log

See previous commits:

```bash
git log
```

Compact version:

```bash
git log --oneline
```

Example:

```text
a31f92c Updated backtracking notes
b82cd11 Added binary search notes
7f21a03 Initial SDE preparation notes
```

---

# 10. Git Remote

A remote is the GitHub repository connected to my local repository.

### See remotes

```bash
git remote -v
```

Example:

```text
origin  https://github.com/ShubhangiChavan27/Obsidian.git (fetch)
origin  https://github.com/ShubhangiChavan27/Obsidian.git (push)
```

### `origin`

`origin` is simply the conventional name given to the remote GitHub repository.

---

# 11. Connect Local Repository to GitHub

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
```

Example:

```bash
git remote add origin https://github.com/ShubhangiChavan27/Obsidian.git
```

Verify:

```bash
git remote -v
```

---

# 12. Push

Push local commits to GitHub:

```bash
git push
```

For the first push:

```bash
git push -u origin main
```

### What does `-u` mean?

It establishes the upstream relationship between:

```text
local main
     ↓
origin/main
```

After that, I can normally use:

```bash
git push
```

instead of:

```bash
git push -u origin main
```

---

# 13. Pull

If changes exist on GitHub that are not on my computer:

```bash
git pull
```

Think:

```text
GitHub
   ↓
git pull
   ↓
My local repository
```

---

# 14. Fetch vs Pull

### `git fetch`

Downloads information about remote changes but does not merge them into my current branch.

```bash
git fetch
```

### `git pull`

Fetches remote changes and integrates them into my current branch.

```bash
git pull
```

Simple mental model:

```text
fetch = "Tell me what changed."

pull  = "Bring those changes into my branch."
```

---

# 15. Daily Obsidian Workflow

After making notes:

```bash
git status
```

Review changes.

Then:

```bash
git add .
```

Commit:

```bash
git commit -m "Updated DSA notes"
```

Push:

```bash
git push
```

### My standard workflow

```text
Write notes in Obsidian
        ↓
git status
        ↓
git add .
        ↓
git commit -m "..."
        ↓
git push
        ↓
GitHub updated
```

---

# 16. Useful Inspection Commands

### See current branch

```bash
git branch --show-current
```

### See remote

```bash
git remote -v
```

### See commit history

```bash
git log --oneline
```

### See status

```bash
git status
```

### See what changed

```bash
git diff
```

### See staged changes

```bash
git diff --staged
```

---

# 17. Git Diff

Suppose I changed:

```text
Generate Parentheses.md
```

Before committing:

```bash
git diff
```

shows the changes between the working directory and the last commit.

After:

```bash
git add .
```

use:

```bash
git diff --staged
```

to see what is about to be committed.

---

# 18. Untracked vs Modified

### Untracked

Git has never tracked the file.

```text
?? NewNote.md
```

Fix:

```bash
git add NewNote.md
```

### Modified

Git already knows the file, but it changed.

```text
modified: ExistingNote.md
```

Fix:

```bash
git add ExistingNote.md
```

---

# 19. `.gitignore`

`.gitignore` tells Git which files/folders should not be tracked.

Example:

```gitignore
.DS_Store
Thumbs.db
*.tmp

.obsidian/workspace.json
.obsidian/workspace-mobile.json
```

Check whether something is ignored:

```bash
git status
```

Ignored files normally won't appear as untracked files.

---

# 20. Common Git Errors

## Error 1

```text
error: src refspec main does not match any
```

### Usually means

There is no commit on the `main` branch yet.

Check:

```bash
git log --oneline
```

If there are no commits:

```bash
git add .
git commit -m "Initial commit"
git branch -M main
git push -u origin main
```

---

# 21. Error 2 — Author Identity Unknown

Example:

```text
Author identity unknown
```

Git needs my name and email.

Configure once:

```bash
git config --global user.name "Your Name"
```

```bash
git config --global user.email "your-email@example.com"
```

Check:

```bash
git config --global user.name
```

```bash
git config --global user.email
```

Then commit again:

```bash
git commit -m "Initial commit"
```

---

# 22. Error 3 — Nothing to Commit

```text
nothing to commit, working tree clean
```

This is **not an error**.

It means:

```text
My working files
      =
Last committed version
```

There are no new changes for Git to commit.

---

# 23. Error 4 — Everything Up-to-Date

```text
Everything up-to-date
```

This means my local commits have already been pushed to the remote repository.

---

# 24. Important Git Concepts

## Repository

A folder tracked by Git.

```text
My Brain/
└── .git/
```

## Commit

A saved snapshot of changes.

```text
commit = snapshot
```

## Branch

An independent line of development.

For my notes:

```text
main
```

is sufficient.

## Remote

A repository hosted somewhere else, usually GitHub.

```text
origin → GitHub repository
```

---

# 25. Local vs Remote

```text
                 GitHub
              origin/main
                  ↑
                  │ git push
                  │
        ┌──────────────────┐
        │ Local Repository  │
        │      main         │
        └──────────────────┘
                  ↑
                  │ git commit
                  │
             Staging Area
                  ↑
                  │ git add
                  │
           Working Directory
             (Obsidian)
```

---

# 26. Recommended Commit Style

Use:

```text
verb + what changed
```

Good:

```text
Added binary search notes
Updated OS process scheduling notes
Added generate parentheses dry run
Added SQL self join examples
Updated C++ STL notes
```

Avoid:

```text
changes
update
stuff
notes
final
```

---

# 27. Git Configuration

### View all Git configuration

```bash
git config --list
```

### Set username

```bash
git config --global user.name "Your Name"
```

### Set email

```bash
git config --global user.email "your-email@example.com"
```

The `--global` option means the setting applies to Git repositories on my computer.

---

# 28. Undoing Changes — Basic

## Discard changes in a modified file

```bash
git restore filename.md
```

⚠️ This discards the uncommitted changes in that file.

Use carefully.

---

# 29. Unstage a File

If I ran:

```bash
git add .
```

but don't want a particular file staged:

```bash
git restore --staged filename.md
```

The file remains modified, but it is removed from the staging area.

---

# 30. Useful Command Cheat Sheet

|Task|Command|
|---|---|
|Check Git version|`git --version`|
|Check status|`git status`|
|Initialize repo|`git init`|
|Add everything|`git add .`|
|Add file|`git add file.md`|
|Commit|`git commit -m "message"`|
|View commits|`git log --oneline`|
|View branches|`git branch`|
|Current branch|`git branch --show-current`|
|Rename branch|`git branch -M main`|
|View remote|`git remote -v`|
|Add remote|`git remote add origin URL`|
|Push|`git push`|
|First push|`git push -u origin main`|
|Pull|`git pull`|
|Fetch|`git fetch`|
|See unstaged changes|`git diff`|
|See staged changes|`git diff --staged`|
|Unstage file|`git restore --staged file`|
|Discard file changes|`git restore file`|

---

# 31. My Obsidian Backup Routine

Every time I finish a meaningful study session:

```bash
git status
```

If there are changes:

```bash
git add .
```

Then:

```bash
git commit -m "Updated <topic> notes"
```

Then:

```bash
git push
```

Example:

```bash
git status

git add .

git commit -m "Added generate parentheses backtracking notes"

git push
```

---

# 32. Golden Rules

> [!tip] Remember these

### Rule 1

```text
git add
```

does **not** save a commit.

It only puts changes into the staging area.

### Rule 2

```text
git commit
```

saves the snapshot **locally**.

### Rule 3

```text
git push
```

sends committed changes to GitHub.

### Rule 4

If I haven't committed, `git push` has nothing new to push.

### Rule 5

When confused:

```bash
git status
```

is usually the first command to run.

---

# 33. The 4 Commands I Should Memorize First

If I forget everything else:

```bash
git status
```

```bash
git add .
```

```bash
git commit -m "What I changed"
```

```bash
git push
```

Mental model:

```text
status → What changed?

add    → Select changes

commit → Save snapshot

push   → Send to GitHub
```

---

# 34. My Current Obsidian Setup

Repository:

```text
GitHub → ShubhangiChavan27/Obsidian
```

Local vault:

```text
D:/Obsidian/My Brain
```

Main branch:

```text
main
```

Remote:

```text
origin
```

Typical workflow:

```text
Obsidian
   ↓
D:/Obsidian/My Brain
   ↓
git add .
   ↓
git commit
   ↓
git push
   ↓
GitHub
```

> [!success] Goal  
> I am intentionally using Git Bash manually to become comfortable with Git rather than hiding Git behind an Obsidian plugin.