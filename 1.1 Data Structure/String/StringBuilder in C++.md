## 1. Concept

In Java and C#, `StringBuilder` is a class used to build a string step by step in an efficient way.

**C++ does not have a class named `StringBuilder`.** It does not need one, because `std::string` is **mutable** (you can change it in place). So in C++ you use:

|Option|Header|Best for|
|---|---|---|
|`std::string` with `+=` or `append()`|`<string>`|Most cases. This is the normal "StringBuilder" in C++|
|`std::ostringstream`|`<sstream>`|Mixing many types (int, double, string) with `<<`|
|Your own wrapper class||Practice, interviews, or when you want a Java-like API|

### Why this matters (performance)

Each time you write `result = result + "x"`, C++ makes a **new** string and **copies** all old characters into it. In a loop of `n` steps, the total work becomes O(n^2).

With `result += "x"`, the string grows **in place**. The string keeps extra space (capacity), so one append costs **amortized O(1)**. The total work for `n` appends is O(n).

|Way of building|Time for n appends|
|---|---|
|`result = result + piece` in a loop|O(n^2) (avoid this)|
|`result += piece` in a loop|O(n)|
|`result.reserve(n)` first, then `+=`|O(n), with fewer memory allocations|

---

## 2. Syntax: `std::string` as a builder

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string builder;                 // empty string

    builder += "Hello";             // append a C-string
    builder += ' ';                 // append one character
    builder.append("World");        // append() does the same as +=
    builder.push_back('!');         // add one character at the end

    cout << builder << endl;        // Hello World!

    builder.insert(0, ">> ");       // insert at position 0
    cout << builder << endl;        // >> Hello World!

    builder.erase(0, 3);            // remove 3 characters from position 0
    cout << builder << endl;        // Hello World!

    builder.pop_back();             // remove the last character
    cout << builder << endl;        // Hello World

    cout << "Length: " << builder.size() << endl;   // 11

    builder.clear();                // make it empty again
    cout << "Empty? " << builder.empty() << endl;   // 1 (true)

    return 0;
}
```

### Dry run

|Step|Code|`builder` after|Output|
|---|---|---|---|
|1|`builder += "Hello"`|`Hello`||
|2|`builder += ' '`|`Hello`||
|3|`builder.append("World")`|`Hello World`||
|4|`builder.push_back('!')`|`Hello World!`||
|5|print|`Hello World!`|`Hello World!`|
|6|`insert(0, ">> ")`|`>> Hello World!`|`>> Hello World!`|
|7|`erase(0, 3)`|`Hello World!`|`Hello World!`|
|8|`pop_back()`|`Hello World`|`Hello World`|
|9|`size()`|`Hello World`|`Length: 11`|
|10|`clear()`, `empty()`|`` (empty)|`Empty? 1`|

### Java StringBuilder and C++ string: quick map

|Java `StringBuilder`|C++ `std::string`|
|---|---|
|`sb.append(x)`|`s += x;` or `s.append(x);`|
|`sb.toString()`|`s` (it is already a string)|
|`sb.length()`|`s.size();` or `s.length();`|
|`sb.insert(i, x)`|`s.insert(i, x);`|
|`sb.deleteCharAt(i)`|`s.erase(i, 1);`|
|`sb.setCharAt(i, c)`|`s[i] = c;`|
|`sb.charAt(i)`|`s[i]` or `s.at(i)`|
|`sb.reverse()`|`reverse(s.begin(), s.end());` (needs `<algorithm>`)|
|`sb.setLength(0)`|`s.clear();`|

---

## 3. Use `reserve()` when you know the size

`reserve(n)` asks for memory for `n` characters **in advance**. The string does not need to grow again and again.

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string builder;
    builder.reserve(1000);   // ask for space for 1000 characters

    for (int i = 0; i < 1000; i++) {
        builder += 'a';      // no new memory allocation happens here
    }

    cout << "Size: " << builder.size() << endl;         // 1000
    cout << "Capacity >= 1000? "
         << (builder.capacity() >= 1000) << endl;       // 1 (true)
    return 0;
}
```

- `size()` = how many characters are in the string now.
- `capacity()` = how many characters fit before new memory is needed.
- `reserve()` changes the capacity, not the size.

---

## 4. Syntax: `std::ostringstream`

Use it when you want to join **different types** (numbers and text) with `<<`, like `cout` but into a string.

```cpp
#include <iostream>
#include <sstream>    // needed for ostringstream
#include <string>
using namespace std;

int main() {
    ostringstream builder;

    string studentName = "Asha";
    int studentAge = 30;
    int studentScore = 95;

    // Write different types in one chain
    builder << "Name: " << studentName
            << ", Age: " << studentAge
            << ", Score: " << studentScore;

    string result = builder.str();   // get the final string
    cout << result << endl;          // Name: Asha, Age: 30, Score: 95

    // To reuse the same builder, reset it
    builder.str("");                 // clear the text
    builder.clear();                 // clear error flags
    builder << "New text";
    cout << builder.str() << endl;   // New text

    return 0;
}
```

### Dry run

|Step|Code|Text inside `builder`|
|---|---|---|
|1|`<< "Name: "`|`Name:`|
|2|`<< studentName`|`Name: Asha`|
|3|`<< ", Age: "`|`Name: Asha, Age:`|
|4|`<< studentAge`|`Name: Asha, Age: 30`|
|5|`<< ", Score: "`|`Name: Asha, Age: 30, Score:`|
|6|`<< studentScore`|`Name: Asha, Age: 30, Score: 95`|
|7|`str()`|returns `Name: Asha, Age: 30, Score: 95`|
|8|`str("")` and `clear()`|(empty)|
|9|`<< "New text"`|`New text`|

### `string` or `ostringstream`?

- Use **`string` with `+=`** for plain text work. It is simple and fast.
- Use **`ostringstream`** when you must format many different types, or use stream settings such as `setprecision` and `setw`.
- To convert one number, `to_string(number)` is enough.

---

## 5. Common mistakes

```cpp
string a = "abc" + "def";        // ERROR: you cannot add two C-string literals
string b = "abc" + 5;            // WRONG: moves the pointer, does not join text
string c = "abc" + to_string(5); // CORRECT: abc5
string d = string("abc") + "def";// CORRECT: first one is a std::string
```

- **Do not** write `result = result + piece;` inside a big loop. Use `result += piece;`.
- `"text" + number` does not join. It moves the pointer into the text. Use `to_string(number)`.
- `s[i]` does not check bounds. `s.at(i)` throws an exception if `i` is out of range.
- `erase(position, count)`: the second value is the **count**, not the end index.

---

## 6. Build your own `StringBuilder` class

This gives you a Java-like API. It is a good practice exercise.

### Logic

- Store characters in a `vector<char>` (it grows by itself).
- Each `append` function adds characters at the end and returns `*this`.
- Returning `*this` (a reference to the same object) allows **method chaining**: `sb.append("a").append("b")`.
- `toString()` creates a `std::string` from the buffer.

```cpp
#include <algorithm>   // reverse
#include <iostream>
#include <string>
#include <vector>
using namespace std;

class StringBuilder {
private:
    vector<char> buffer;   // holds all characters built so far

public:
    // Append a whole string
    StringBuilder& append(const string& text) {
        buffer.insert(buffer.end(), text.begin(), text.end());
        return *this;      // return the same object for chaining
    }

    // Append one character
    StringBuilder& append(char singleChar) {
        buffer.push_back(singleChar);
        return *this;
    }

    // Append a number (converted to text first)
    StringBuilder& append(int number) {
        return append(to_string(number));
    }

    // Reverse all characters in place
    StringBuilder& reverse() {
        std::reverse(buffer.begin(), buffer.end());
        return *this;
    }

    // Remove all characters
    void clear() {
        buffer.clear();
    }

    size_t length() const {
        return buffer.size();
    }

    // Create the final string
    string toString() const {
        return string(buffer.begin(), buffer.end());
    }
};

int main() {
    StringBuilder sb;
    sb.append("Id: ").append(42).append('!');

    cout << sb.toString() << endl;   // Id: 42!
    cout << sb.length() << endl;     // 7

    sb.reverse();
    cout << sb.toString() << endl;   // !24 :dI
    return 0;
}
```

### Dry run

|Step|Call|`buffer` content|Note|
|---|---|---|---|
|1|`append("Id: ")`|`I d : (space)`|4 characters added|
|2|`append(42)`|`Id: 42`|`to_string(42)` gives `"42"`, then it is appended|
|3|`append('!')`|`Id: 42!`|1 character added|
|4|`toString()`||prints `Id: 42!`|
|5|`length()`||prints `7`|
|6|`reverse()`|`!24 :dI`|all characters are reversed|
|7|`toString()`||prints `!24 :dI`|

---

## 7. Example problem: compress a string

**Problem:** Compress a string by writing each character followed by how many times it repeats in a row. `"aaabbc"` becomes `"a3b2c1"`.

### Logic

1. Keep a `count` of the current repeated character (start with 1).
2. Move from index 1 to the end of the string (include one step past the end, to finish the last group).
3. If the current character equals the previous one, increase `count`.
4. Otherwise, the group has ended. Append the previous character and its `count` to the builder, and reset `count` to 1.

**Complexity:** Time O(n), Space O(n).

```cpp
#include <iostream>
#include <string>
using namespace std;

string compressString(const string& text) {
    if (text.empty()) {
        return "";
    }

    string compressed;          // our string builder
    int repeatCount = 1;        // how many times the current character repeats

    // Go one step past the end so the last group is also written
    for (size_t index = 1; index <= text.size(); index++) {
        bool sameAsPrevious = (index < text.size()) && (text[index] == text[index - 1]);

        if (sameAsPrevious) {
            repeatCount++;
        } else {
            compressed += text[index - 1];             // the character
            compressed += to_string(repeatCount);      // how many times
            repeatCount = 1;                           // start a new group
        }
    }
    return compressed;
}

int main() {
    cout << compressString("aaabbc") << endl;   // a3b2c1
    return 0;
}
```

### Dry run with `"aaabbc"`

Indexes: `a(0) a(1) a(2) b(3) b(4) c(5)`, size is 6.

|`index`|Compare|`sameAsPrevious`|Action|`repeatCount`|`compressed`|
|---|---|---|---|---|---|
|1|`a` and `a`|true|count up|2|``|
|2|`a` and `a`|true|count up|3|``|
|3|`b` and `a`|false|write `a3`, reset|1|`a3`|
|4|`b` and `b`|true|count up|2|`a3`|
|5|`c` and `b`|false|write `b2`, reset|1|`a3b2`|
|6|`index == size`|false|write `c1`, reset|1|`a3b2c1`|

Result: `a3b2c1`

---

## 8. Example: join numbers with commas

**Problem:** Turn `{1, 2, 3}` into the text `"1,2,3"`.

```cpp
#include <iostream>
#include <string>
#include <vector>
using namespace std;

string joinWithComma(const vector<int>& numbers) {
    string result;

    for (size_t index = 0; index < numbers.size(); index++) {
        if (index > 0) {
            result += ",";                       // separator before every item except the first
        }
        result += to_string(numbers[index]);
    }
    return result;
}

int main() {
    vector<int> numbers = {1, 2, 3};
    cout << joinWithComma(numbers) << endl;      // 1,2,3
    return 0;
}
```

### Dry run

|`index`|`numbers[index]`|Add separator?|`result`|
|---|---|---|---|
|0|1|no (first item)|`1`|
|1|2|yes|`1,2`|
|2|3|yes|`1,2,3`|

---

## 9. Quick revision

- C++ has **no** `StringBuilder` class. `std::string` is mutable, so it works as one.
- Use `+=`, `append()`, `push_back()`, `insert()`, `erase()`, `pop_back()`, `clear()`.
- **Avoid** `s = s + x` in loops. It copies the whole string each time, so total cost is O(n^2).
- `+=` is amortized O(1) per append.
- `reserve(n)` prepares memory in advance. It changes `capacity()`, not `size()`.
- `ostringstream` + `<<` + `.str()` is useful for mixing types.
- Use `to_string(number)` to convert numbers. Never write `"text" + number`.
- A custom builder returns `*this` to allow method chaining.

## 10. Practice problems

- [ ] Reverse words in a string
- [ ] String compression (done above)
- [ ] Valid palindrome
- [ ] Add binary strings
- [ ] Multiply strings
- [ ] Longest common prefix
- [ ] Zigzag conversion