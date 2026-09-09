#windows #cli #cmd #powershell #dev-setup

Quick reference for common terminal commands during C++ dev setup — CMD and PowerShell often differ in syntax even for the same task.

| Task                      | CMD                                | PowerShell                      | Notes                                             |
| ------------------------- | ---------------------------------- | ------------------------------- | ------------------------------------------------- |
| **Show current folder**   | `cd`                               | `pwd`                           | Shows your current location                       |
| **List files/folders**    | `dir`                              | `ls` or `dir`                   | `ls` is an alias for PowerShell's `Get-ChildItem` |
| **Enter a folder**        | `cd FolderName`                    | `cd FolderName`                 | Example: `cd LogicBuilding`                       |
| **Go back one folder**    | `cd ..`                            | `cd ..`                         | `..` means parent directory                       |
| **Go back two folders**   | `cd ..\..`                         | `cd ..\..`                      | Move up two levels                                |
| **Go to specific folder** | `cd D:\IDE\LogicBuilding`          | `cd D:\IDE\LogicBuilding`       | Absolute path                                     |
| **Change drive**          | `D:`                               | `D:`                            | Switch from `C:` to `D:`                          |
| **Change drive + folder** | `cd /d "D:\Software\C++ Projects"` | `cd "D:\Software\C++ Projects"` | `/d` in CMD changes drive + directory             |
| **Create folder**         | `mkdir FolderName`                 | `mkdir FolderName`              | Example: `mkdir Day3`                             |
| **Run executable**        | `hello.exe`                        | `.\hello.exe`                   | PowerShell uses `.\` for current directory        |
| **Show PATH**             | `echo %PATH%`                      | `echo $env:Path`                | Displays PATH environment variable                |
| **Compiler version**      | `g++ --version`                    | `g++ --version`                 | Shows installed GCC/G++ version                   |
| **Find g++ location**     | `where g++`                        | `where.exe g++`                 | Shows where Windows finds `g++.exe`               |
| **Delete file**           | `del hello.cpp`                    | `del hello.cpp`                 | Deletes a file                                    |
| **Delete folder**         | `rmdir FolderName`                 | `rmdir FolderName`              | Removes a folder                                  |
| **Display file contents** | `type hello.cpp`                   | `cat hello.cpp`                 | Displays contents in terminal                     |
- If file name contains spaces, use "file name" ex. cd "My Workspace"

- cd /d "D:\Software\C++ Projects" : `/d` option changes both the **drive** and the **directory**. Notice the double quotes because the folder name contains a space (`C++ Projects`).

---

## Related

- [[Windows Environment Variables]]
- [[MinGW installation]]
- [[VS Code Build and Debug Setup]]