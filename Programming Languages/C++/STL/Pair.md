**Syntax:**

The pair container is defined in `<utility>` header file.

`#include <utility>`
`std::pair<data_type1, data_type2> pair_name;`

> pair <T1, T2> p;

where,
- T1: Data type of the first element.
- T2: Data type of the second element.
- p:  Name assigned to the pair.

## Declaration and Initialization

In C++, pair can be declared and initialized in multiple ways as shown below:
### 1. Using curly braces {}

    pair<int, string> p1 = {1, "Apple"};
    cout << p1.first << " " << p1.second << endl;

**Note:** In pair, first and second values are stored as data members. So, we can access them by using their name with (.) operator.

### 2. Using make_pair()

    pair<int, string> p2 = make_pair(2, "Banana");
    cout << p2.first << " " << p2.second << endl;

### 3. Default Constructor + Assignment

    pair<int, string> p3;
    p3.first = 3;
    p3.second = "Cherry";
    cout << p3.first << " " << p3.second << endl;

### 4. Structured bindings (C++17) - Unpacking the pair
- Structured bindings let you split a pair into two separate variables in one step, (instead of using .first and .second).
- It makes the code cleaner and easier to read, but it works only in C++17 or later.

    `pair<int, string> myPair = {1, "Geeks"};`
    `auto [number, text] = myPair;`
    `cout << "Number: " << number << "\n";`
    `cout << "Text: " << text << "\n";`
