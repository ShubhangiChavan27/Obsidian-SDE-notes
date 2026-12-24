## ❌ Incorrect Syntax

```cpp
// Compilation Error: Type specifiers inside initializer list & using variables before declaration
vector<int> position = {int first, int last}; 
int first = ...;
int last = ...;                                                                    
```

## Key Rules

1. **Declare Variables First:** Variables must be declared and defined before being passed into containers like `std::vector`.

2. **No Types in Initializer Lists:** Initializer lists `{}` expect initialized values or variable names, not type declarations (`int`).

```
// 1. Declare and compute variables first
int first = -1; // Binary search logic for first position
int last = -1;  // Binary search logic for last position

// 2. Return directly using an initializer list
return {first, last}; 
```

**Alternatively**

`int first = ...;`
`int last = ...;`
`vector<int> position = {first, last};`
`return position;`