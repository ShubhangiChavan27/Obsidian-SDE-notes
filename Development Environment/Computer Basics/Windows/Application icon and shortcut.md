#windows #troubleshooting #mental-model

# Why an Application Icon May Appear as a White Document

A Windows application shortcut normally displays the application's own icon. If it instead appears as a blank white document/page, Windows is usually unable to retrieve the correct icon.

![[Obsidian shortcut.png]]

## Common reasons

1. **Incorrect icon path**
    
    - The shortcut may still point to an old `.exe` location.
    - Example: 
        ```text
        Old: D:\Growth Journal\Obsidian\Obsidian.exe
        New: D:\Obsidian\Obsidian\Obsidian.exe
        ```
        
1. **Icon cache problem**
    - Windows stores application icons in an icon cache.
    - If the cache becomes corrupted or outdated, icons may appear blank.
2. **Application was moved**
    - Moving an application to another folder can leave an old shortcut/icon reference behind.
3. **Broken shortcut**    
    - The shortcut may still exist even though the executable it references has been moved or deleted.

## Shortcut vs Application

A shortcut is not the application itself.

Think of it like:

```text
Shortcut
   ↓
points to
   ↓
Application (.exe)
```

For example:

```text
Desktop
└── Obsidian shortcut
        ↓
D:\Obsidian\Obsidian\Obsidian.exe
```

Deleting the shortcut does not normally delete the application or your Obsidian vault.

## How to Check a Shortcut

Right-click the shortcut → **Properties** → **Shortcut**

Important fields:

**Target** Shows the executable that the shortcut launches. Example:

```text
D:\Obsidian\Obsidian\Obsidian.exe
```

**Start in** Shows the working directory used when launching the application. Example:

```text
D:\Obsidian\Obsidian
```

**Change Icon** Allows Windows to use an icon from another executable or an `.ico` file.

## Important Observation from My Obsidian Case

The shortcut had:

```text
Target:
D:\Obsidian\Obsidian\Obsidian.exe
```

but Windows was trying to find the icon at:

```text
D:\Growth Journal\Obsidian\Obsidian.exe
```

This indicates that the shortcut's executable target and its icon reference can be different.

**Therefore:** A shortcut can launch the correct application while still displaying the wrong/missing icon.

## Custom Shortcut Icons

Windows allows a shortcut to use a custom icon.

Possible sources:

```text
Application.exe
      ↓
contains icons

OR

custom-icon.ico
      ↓
used directly by shortcut
```

So an Obsidian shortcut could technically display:

```text
🧠 My Brain
```

while still launching:

```text
Obsidian.exe
```

The icon is only a visual representation of the shortcut.

## Key Takeaway

Blank white document icon ≠ necessarily broken application.

First check:

```text
Does the Target point to the correct .exe?
              ↓
        Yes → application is probably fine
              ↓
        Check/fix the icon
```

## Mental Model

- **Shortcut** = signboard
- **.exe** = actual building
- **Icon** = picture on the signboard

Changing the signboard picture doesn't change the building.