# Node Pointer (`node*`) and Custom Data Types in Linked Lists

> [!info] Core Concept
> 
> In C/C++, user-defined types like `[[struct]]` and `[[class]]` allow you to create custom data types. A **`node*`** is a pointer that holds the memory address of a node instance, forming the backbone of dynamic data structures like `[[Linked Lists]]`.  
> This ability to treat your own structures as data types is what allows you to build dynamic data structures like linked lists, trees, and graphs that can grow or shrink while your program runs.
> 


## 1. Using a `struct` (Traditional Approach)

By default, members of a `struct` are `public`. This makes `struct` the preferred and idiomatic choice for simple data containers like linked list nodes.  Because a structure can contain a pointer to **itself** (known as a self-referential structure), you can chain multiple independent blocks of memory together:

``` c++
// Definition of a linked list node using struct
struct node {
    int data;       // Stores the value
    node* next;     // Pointer to the next node (self-referential)
};

// Usage
int main() {
    node* head = new node{10, nullptr}; // Creating a node pointer
    return 0;
}
```

## 2. Using a `class` (Object-Oriented Approach)

You can achieve the exact same functionality using a `class`. However, because `class` members are **private** by default, you must explicitly declare your data members and pointer as `public` (or use getter/setter methods).

C++

``` c++
// Definition of a linked list node using class
class node {
public:
    int data;       // Must be explicitly public
    node* next;     // Pointer to the next node

    // Optional constructor for convenience
    node(int val) {
        data = val;
        next = nullptr;
    }
};

// Usage
int main() {
    node* head = new node(10); // Creating a node pointer with a class
    return 0;
}
```

## Key Differences: `struct` vs `class` for Nodes

|**Feature**|**struct**|**class**|
|---|---|---|
|**Default Visibility**|`public`|`private`|
|**Idiomatic Use**|Standard for plain old data (POD) and simple nodes|Used when you want encapsulation, methods, or constructor logic built-in|
|**Pointer Usage (`node*`)**|Identical|Identical|
