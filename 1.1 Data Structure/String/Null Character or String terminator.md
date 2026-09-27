### C++ -Null Character `'\0'` in Strings
## 1. What is the Null Character?

The null character is:

```cpp
'\0'
```

- It represents the **end of a C-style string**.
    
- ASCII value = `0`.
    
- `'\0'` is **not** the same as `'0'`.
    

| Character | Meaning                                | ASCII |
| --------- | -------------------------------------- | ----: |
| `'\0'`    | Null character / ==string terminator== |     0 |
| `'0'`     | Character zero                         |    48 |

## 2. Why does a string need `'\0'`?

A C-style string stores characters followed by `'\0'`.

```cpp
char s[] = "CAT";
```

Conceptually:

```text
Index:   0     1     2     3
       +-----+-----+-----+------+
s[i]   | 'C' | 'A' | 'T' | '\0' |
       +-----+-----+-----+------+
```

The `'\0'` tells the program:

> **"The string ends here."**

## 3. `while(s[i])` — IMPORTANT

Suppose:

```cpp
string s = "CAT";
int i = 0;
while (s[i]) {
    cout << s[i];
    i++;
}
```

This means:

```cpp
while (s[i] != '\0')
```

In other words:

> **Keep looping while `s[i]` is NOT the null character.**

### Why?

`'\0'` has value `0`, and `0` is treated as **false** in a condition.

```text
'C' → non-zero → true  → continue
'A' → non-zero → true  → continue
'T' → non-zero → true  → continue
'\0' → 0       → false → stop
```

## 4. Dry Run

For:

```cpp
string s = "CAT";
```

Conceptually:

```text
Index     s[i]      Condition
--------------------------------
  0        'C'       true
  1        'A'       true
  2        'T'       true
  3       '\0'       false → STOP
```

Output:

```text
CAT
```

## 5. Two equivalent conditions

These are equivalent:

```cpp
while (s[i])
```

and:

```cpp
while (s[i] != '\0')
```

For revision, remember:

```text
while(s[i])
     ↓
while(s[i] != '\0')
     ↓
"Continue until end of string"
```

## 6. `'\0'` vs `'0'`

```cpp
'\0'  → null character → value 0 → string terminator
'0'   → character zero → value 48
```

Example:

```cpp
if (s[i] == '\0')
    // end of C-style string
```

This is **not**:

```cpp
if (s[i] == '0')
```

## 7. C-style string

```cpp
char s[] = "CAT";
```

Memory:

```text
'C' → 'A' → 'T' → '\0'
```

The `'\0'` is automatically added when a string literal initializes a character array.

## 8. `'\0'` vs `nullptr`

Don't confuse:

```cpp
'\0'      // null CHARACTER
nullptr   // null POINTER
```

Example:

```cpp
char c = '\0';
int* p = nullptr;
```

## 9. Important note about `std::string`

For:

```cpp
string s = "CAT";
```

normally prefer:

```cpp
s.size()
```

or:

```cpp
for (char c : s)
```

instead of manually checking `'\0'`.  
However, understanding `'\0'` is important because many **C-style string problems and character-array problems** use it.

## 10. Quick Revision

```text
'\0'
 ↓
Null character
 ↓
Value = 0
 ↓
Represents END of a C-style string
```

Therefore:

```cpp
while (s[i])
```

means:

```cpp
while (s[i] != '\0')
```

### ⭐ One-line memory trick

> **`while(s[i])` = "keep going while the current character is not `'\0'`."**