## Core Idea

A `std::string` in C++ behaves like a `std::vector<char>`. Both are ==mutable, support iterators,== and work with the same standard algorithms. This is different from Python and Java, where strings are immutable. This is the single most important thing to remember for C++.

---

## Quick Comparison Table

|Concept|Array / Vector|String|Same or Different|
|---|---|---|---|
|Length|`vec.size()`|`s.size()` or `s.length()`|Same|
|Indexing|`vec[2]`|`s[2]`|Same|
|Traversal|`for (int x : vec)`|`for (char c : s)`|Same|
|Slicing|Manual range with iterators|`s.substr(pos, len)`|Different syntax|
|Concatenation|`vec.insert(...)`|`s1 + s2`|Different syntax|
|Searching|`std::find(vec.begin(), vec.end(), val)`|`s.find("sub")`|Different function names|
|Modifying an element|`vec[0] = 5`|`s[0] = 'x'`|Same — both mutable in C++|
|Reversing|`std::reverse(vec.begin(), vec.end())`|`std::reverse(s.begin(), s.end())`|Same|
|Comparing|`vec1 == vec2`|`s1 == s2`|Same — value comparison|
|Copying|`vector<int> copy = vec`|`string copy = s`|Same — deep copy|

---

## Code Reference

### Length

```cpp
// Getting the size of a vector and a string
std::vector<int> numbers = {10, 20, 30};
std::string word = "hello";

int vectorLength = numbers.size();  // 3
int stringLength = word.size();     // 5
```

### Indexing

```cpp
// Accessing elements by index — zero based, O(1) time
std::vector<int> numbers = {10, 20, 30};
std::string word = "hello";

int firstNumber = numbers[0];   // 10
char firstLetter = word[0];     // 'h'
```

### Traversal

```cpp
// Visiting every element once using range-based for loops
std::vector<int> numbers = {10, 20, 30};
std::string word = "hello";

for (int num : numbers) {
    std::cout << num << " ";
}

for (char letter : word) {
    std::cout << letter << " ";
}
```

### Slicing / Substring

```cpp
// Vectors need iterator ranges; strings have a built-in substr method
std::vector<int> numbers = {10, 20, 30, 40};
std::string word = "hello";

// sub contains {20, 30}, taken from index 1 up to (not including) index 3
std::vector<int> sub(numbers.begin() + 1, numbers.begin() + 3);

// subWord contains "ell", starting at index 1, length 3
std::string subWord = word.substr(1, 3);
```

### Concatenation

```cpp
// Combining two vectors or two strings into one
std::vector<int> firstHalf = {1, 2};
std::vector<int> secondHalf = {3, 4};
firstHalf.insert(firstHalf.end(), secondHalf.begin(), secondHalf.end());
// firstHalf is now {1, 2, 3, 4}

std::string greeting = "Hello";
std::string name = "World";
std::string message = greeting + " " + name;  // "Hello World"
```

### Searching

```cpp
// Linear search — checks each element until a match is found, O(n) time
std::vector<int> numbers = {10, 20, 30};
std::string word = "hello world";

auto it = std::find(numbers.begin(), numbers.end(), 20);
bool found = (it != numbers.end());  // true

size_t position = word.find("world");  // returns index 6
bool foundWord = (position != std::string::npos);  // true
```

### Modifying an Element

```cpp
// Both vectors and strings allow direct modification in C++
std::vector<int> numbers = {10, 20, 30};
std::string word = "hello";

numbers[0] = 99;   // numbers is now {99, 20, 30}
word[0] = 'H';     // word is now "Hello"
```

### Reversing

```cpp
// Same standard algorithm works on both, since both support iterators
std::vector<int> numbers = {10, 20, 30};
std::string word = "hello";

std::reverse(numbers.begin(), numbers.end());  // {30, 20, 10}
std::reverse(word.begin(), word.end());        // "olleh"
```

### Comparing

```cpp
// Both use == for value comparison, unlike Java
std::vector<int> a = {1, 2, 3};
std::vector<int> b = {1, 2, 3};
bool sameVector = (a == b);  // true, compares contents

std::string s1 = "cat";
std::string s2 = "cat";
bool sameString = (s1 == s2);  // true, compares contents
```

### Copying

```cpp
// Assignment creates a deep copy for both types
std::vector<int> original = {1, 2, 3};
std::vector<int> copyVec = original;  // independent copy

std::string originalWord = "hello";
std::string copyWord = originalWord;  // independent copy
```

---

## Time Complexity Cheat Sheet

|Operation|Array / Vector|String|
|---|---|---|
|Access by index|O(1)|O(1)|
|Traversal|O(n)|O(n)|
|Insertion at end|O(1) amortized|O(1) amortized|
|Insertion at middle/start|O(n)|O(n)|
|Deletion|O(n)|O(n)|
|Linear search|O(n)|O(n)|
|Sorting|O(n log n)|O(n log n)|

---
## Summary

| Concept           | Arrays                                       | Strings                          |
| ----------------- | -------------------------------------------- | -------------------------------- |
| Data Type         | Homogeneous elements                         | Characters (can include unicode) |
| Access Time       | O(1) indexing                                | O(1) for index, O(n) for search  |
| Mutability        | Mutable (static arrays), Resizable (dynamic) | Immutable in most languages      |
| Key Use Cases     | Heaps, Buffers, Caches                       | Text Processing, Input Parsing   |
| Common Algorithms | Binary Search, Merge Sort                    | KMP, Rabin-Karp, Two-Pointer     |

---
## Things to Remember

- In C++, `std::string` is mutable — this is an exception compared to Python and Java, where strings are immutable.
- Static C-style arrays (`int arr[5]`) do not store their own size — you must track it separately or use `sizeof(arr)/sizeof(arr[0])`.
- `std::vector` and `std::string` both support iterators, so many standard algorithms (`std::reverse`, `std::find`, `std::sort`) work identically on both.
- `substr()` and string concatenation with `+` are built-in conveniences for strings that vectors do not have; vectors need iterator-based workarounds instead.