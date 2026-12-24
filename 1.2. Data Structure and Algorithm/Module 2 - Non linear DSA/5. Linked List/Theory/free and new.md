In C and C++, ==🟡dynamic memory management== is handled manually because objects and variables are allocated on the ==🟡heap== rather than the stack. However, the languages use different syntax and functions for freeing that memory.

### 1. `free()` in C

In C, dynamic memory allocation is handled using standard library functions from `<stdlib.h>`, specifically `malloc()`, `calloc()`, and `realloc()`. To release that memory back to the system, you use the **`free()`** function.

- **How it works:** It takes a pointer to the previously allocated memory block and deallocates it. It does not know the size of the block, so tracking sizes is managed by the C runtime.
    
- **Syntax:** `free(ptr);`

```c++
#include <stdio.h>
#include <stdlib.h>

int main() {
    // Allocate memory for an integer on the heap
    int* ptr = (int*)malloc(sizeof(int));
    if (ptr == NULL) {
        printf("Memory allocation failed!\n");
        return 1;
    }

    *ptr = 42;
    printf("Value: %d\n", *ptr);

    // Free the allocated memory
    free(ptr);
    
    // Good practice: set pointer to NULL to avoid dangling pointer bugs
    ptr = NULL; 

    return 0;
}
```

### 2. `delete` in C++

In C++, raw C-style memory management (`malloc`/`free`) is discouraged because it doesn't support object constructors or destructors. Instead, C++ introduces the **`new`** and **`delete`** operators (as well as `new[]` and `delete[]` for arrays).

- **How it works:**  
    - `delete` calls the **destructor** of the object being destroyed (freeing any resources it holds) and then releases the memory.
        
    - For arrays allocated with `new[]`, you must use **`delete[]`** so the runtime knows to destroy every element in the array.
        
- **Syntax:** `delete ptr;` or `delete[] arr;`

```c++
#include <iostream>

using namespace std;

class MyClass {
public:
    MyClass() { cout << "Constructor called!\n"; }
    ~MyClass() { cout << "Destructor called!\n"; }
};

int main() {
    // Allocate memory and call constructor using 'new'
    MyClass* obj = new MyClass();

    // Free memory and call destructor using 'delete'
    delete obj; 
    obj = nullptr; // Good practice

    return 0;
}
```

### Key Differences at a Glance

| **Feature**                  | **free() (C)**                               | **delete (C++)**                                           |
| ---------------------------- | -------------------------------------------- | ---------------------------------------------------------- |
| **Language**                 | C (from `<stdlib.h>`)                        | C++ (built-in operator)                                    |
| **Constructors/Destructors** | **Does not** call them (works on raw bytes). | **Calls destructors** automatically before freeing memory. |
| **Type Safety**              | Takes a generic `void*`.                     | Type-aware; knows the exact class/type being deleted.      |
| **Array Handling**           | Uses the same `free()` function.             | Requires a distinct **`delete[]`** operator for arrays.    |
