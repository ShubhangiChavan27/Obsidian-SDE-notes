DRY - Don't Repeat Yourself

## What is a Function?

A function is a ==reusable block== of code designed to perform a ==specific task or computation.== Instead of rewriting the same code multiple times, developers use functions to encapsulate logic that can be called whenever needed. Functions can accept ==inputs== (called ==parameters==) and can return ==outputs== (called ==return values==).

## Writing Modular & Optimized Functions

### 1. Modularity

Modular functions break down ==complex problems into smaller, manageable== pieces. This promotes:

- Readability: Each function does one specific job.
- Reusability: The same function can be reused in different parts of the program.
- Maintainability: Bugs and improvements can be isolated to specific functions.

### 2. Performance Optimization Techniques

#### i. Pure Functions

A pure function has:

- No side effects (doesn't modify external variables or state).
- Same output for the same input.

**Logic:** The function only uses its own input and returns a result, without touching anything outside itself.

```cpp
int square(int x) {
    return x * x;
}
```

#### ii. Lambda Functions

Anonymous, ==inline== functions, often used for short, one-time operations. In C++, a lambda is written with square brackets `[]` followed by the parameters and body.

```cpp
#include <iostream>
using namespace std;

int main() {
    auto doubleValue = [](int x) { return x * 2; };
    cout << doubleValue(4) << endl; // Output: 8
    return 0;
}
```

#### iii. Tail Recursion

An optimization where the ==recursive call is the last statement== in a function, reducing call stack overhead. Some compilers can optimize this pattern (called tail call optimization), but C++ does not guarantee it the way some ==functional languages== do — whether it happens depends on the compiler and the optimization settings used.

```cpp
// The recursive call here is the very last action, so this is tail recursive
int factorialTail(int n, int accumulator = 1) {
    if (n == 0) {
        return accumulator;
    }
    return factorialTail(n - 1, accumulator * n);
}
```

#### iv. Memoization

A technique to ==cache results of expensive function calls== to avoid redundant computations.

**Logic:** Before computing a value, check if it has already been calculated and stored. If yes, return the stored value instead of recalculating it.

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

unordered_map<int, long long> memo; // stores previously computed factorials

long long factorial(int n) {
    if (n == 0) {
        return 1;
    }
    if (memo.find(n) != memo.end()) {
        return memo[n]; // already calculated, so reuse it
    }

    long long result = n * factorial(n - 1);
    memo[n] = result; // save this result before returning
    return result;
}

int main() {
    cout << factorial(5) << endl; // Output: 120
    return 0;
}
```

#### v. Lazy Evaluation

Delays computation until the result is actually needed. This improves performance, especially when handling large data sets. Python has generators built in for this. C++ does not have the same built-in feature, but similar laziness can be achieved using ==iterators==, custom generator-style classes, or the ranges/views introduced in C++20, which compute values ==only when they are accessed rather than all at once==.

### Examples of Optimized Functions

#### Efficient Sum Calculation Using accumulate

**Logic:** Instead of writing a manual loop to add up numbers, the standard library function `accumulate` goes through the list and adds each value to a running total, starting from a given starting value.

```cpp
#include <iostream>
#include <vector>
#include <numeric> // needed for accumulate
using namespace std;

int addNumbers(const vector<int>& numbers) {
    return accumulate(numbers.begin(), numbers.end(), 0); // 0 is the starting total
}

int main() {
    vector<int> nums = {1, 2, 3, 4};
    cout << addNumbers(nums) << endl; // Output: 10
    return 0;
}
```

#### Optimized Factorial Using Memoization

Shown above under Memoization.

#### Parallel Processing Using Threads

**Logic:** Instead of squaring each number one after another, a separate thread is created for each number so the squaring happens at the same time. The main program waits for every thread to finish before reading the results.

```cpp
#include <iostream>
#include <vector>
#include <thread>
using namespace std;

void squareAndStore(int value, int index, vector<int>& results) {
    results[index] = value * value;
}

int main() {
    vector<int> inputs = {1, 2, 3, 4, 5};
    vector<int> results(inputs.size());
    vector<thread> threads;

    // start one thread per input value
    for (size_t i = 0; i < inputs.size(); i++) {
        threads.push_back(thread(squareAndStore, inputs[i], (int)i, ref(results)));
    }

    // wait for every thread to finish before using the results
    for (auto& t : threads) {
        t.join();
    }

    for (int r : results) {
        cout << r << " "; // Output: 1 4 9 16 25
    }
    cout << endl;
    return 0;
}
```

## Scope and Lifetime of Variables

### Static vs Dynamic Scope

- Static (Lexical) Scope: Most modern languages (Python, Java, C++) use static scope, meaning ==variable scope is determined at compile time==, based on where it is written in the code.
- Dynamic Scope: Used in older languages like Lisp. Scope is determined at runtime based on the call stack.

### Memory Allocation: Stack vs Heap

- Stack: Used for static memory allocation, like ==function calls and local variables==. Faster, but limited in size.
- Heap: Used for dynamic memory allocation (e.g., objects created with ==`new`== at ==runtime==). More flexible but slightly slower.

### Garbage Collection

Automatic memory management process where ==unused memory is reclaimed.== It helps prevent memory leaks and improve performance in long-running or high-scale applications.

- Languages like Python and Java provide built-in garbage collection.
- C++ does not have automatic garbage collection. Memory allocated with ==`new` must be released with `delete`==, or managed with smart pointers such as ==`unique_ptr` and `shared_ptr`==, which release memory automatically when they go out of scope.

## Closures and Lexical Scope

### Closure

A closure is a function that =="remembers" the environment in which it was created==, even after the outer function has finished execution. In C++, closures are written as ==lambdas== with a capture list - the part in square brackets that decides which outer variables the lambda keeps access to. `[x]` captures a copy of `x`; `[&x]` captures a reference to `x`.

```cpp
#include <iostream>
using namespace std;

auto outer() {
    int x = 5;
    return [x]() { cout << x << endl; }; // captures a copy of x
}

int main() {
    auto func = outer();
    func(); // Output: 5
    return 0;
}
```

Here, the lambda returned by `outer()` retains its own copy of `x` even after `outer()` has finished running - that's a closure in action.

### Example: Password Strength Checker

Write a function `checkPasswordStrength(password)` that evaluates the strength of a password based on the following criteria:

- Length of at least 8 characters
- Contains at least one uppercase letter
- Contains at least one lowercase letter
- Contains at least one digit
- Contains at least one special character (e.g., !@#$%^&*())

Return:

- "Strong" if all conditions are met
- "Moderate" if 3-4 conditions are met
- "Weak" if fewer than 3 conditions are met

**Logic explanation:** Go through the password once, character by character, and set a flag to true the first time an uppercase letter, lowercase letter, digit, or special character is found. Also check the length separately. At the end, count how many of the five conditions (length, uppercase, lowercase, digit, special character) were satisfied, and use that count to decide which strength label to return.

```cpp
#include <iostream>
#include <string>
#include <cctype> // needed for isupper, islower, isdigit, ispunct
using namespace std;

string checkPasswordStrength(const string& password) {
    int conditionsMet = 0; // counts how many of the 5 rules are satisfied

    // Rule 1: length must be at least 8 characters
    if (password.length() >= 8) {
        conditionsMet++;
    }

    bool hasUpper = false;
    bool hasLower = false;
    bool hasDigit = false;
    bool hasSpecial = false;

    // go through the password once and flag which character types appear
    for (char ch : password) {
        if (isupper(ch)) {
            hasUpper = true;
        } else if (islower(ch)) {
            hasLower = true;
        } else if (isdigit(ch)) {
            hasDigit = true;
        } else if (ispunct(ch)) {
            hasSpecial = true; // treats !@#$%^&*() and similar symbols as special characters
        }
    }

    if (hasUpper) conditionsMet++;
    if (hasLower) conditionsMet++;
    if (hasDigit) conditionsMet++;
    if (hasSpecial) conditionsMet++;

    // decide the strength label based on how many conditions were met
    if (conditionsMet == 5) {
        return "Strong";
    } else if (conditionsMet >= 3) {
        return "Moderate";
    } else {
        return "Weak";
    }
}

int main() {
    cout << checkPasswordStrength("Abc123!@") << endl; // Output: Strong
    cout << checkPasswordStrength("abc123") << endl;    // Output: Weak
    return 0;
}
```