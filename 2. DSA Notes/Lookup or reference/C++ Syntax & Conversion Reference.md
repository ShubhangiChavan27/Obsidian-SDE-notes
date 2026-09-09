
A running note for common C++ syntax and conversions used in DSA problems. Add new entries at the bottom of the relevant section as you come across them.
## String <-> Number Conversions

| Syntax / Code                | What it does                                                                              |
| ---------------------------- | ----------------------------------------------------------------------------------------- |
| `int num = stoi(s);`         | Converts a string to an int. Throws an exception if the string is not a valid number.     |
| `long long num = stoll(s);`  | Converts a string to a long long. Use this when the number is too large for a normal int. |
| `string s = to_string(num);` | Converts a number (int, long, long long, float, double) to a string.                      |
| `int digit = c - '0';`       | Converts a digit character to its numeric value (characters are stored as ASCII values).  |
| `char c = digit + '0';`      | Converts a single digit (0-9) back to its character form.                                 |
## Why stoul, not stoi

- `stoi(s)` parses the string as a **signed** `int`. If the decimal value is larger than `INT_MAX` (2147483647), it throws an `out_of_range` exception.
- `stoul(s)` parses the string as an **unsigned long**, matching the "unsigned integer" requirement of the problem and supporting a much larger range of values safely.
- Using an unsigned type also keeps the bit operations clean, since there is no sign bit to worry about.

So the correct parsing line is:    [[Hamming Weight (count 1s)]]

```cpp
unsigned long number = stoul(s);
```

## Binary <-> Decimal

|Syntax / Code|What it does|
|---|---|
|`int dec = stoi(s, nullptr, 2);`|Converts a binary string (e.g. "1010") to its decimal integer value.|
|`string bin = bitset<8>(num).to_string();`|Converts an integer to its binary string, padded to a fixed width (8 bits here). Needs `#include <bitset>`.|
|`string bin; while(num) { bin += (num % 2) + '0'; num /= 2; } reverse(bin.begin(), bin.end());`|Manual way to convert decimal to binary without `bitset`, when the width should not be fixed.|
|`int dec = 0; for (char c : bin) dec = dec * 2 + (c - '0');`|Manual way to convert a binary string to decimal without `stoi`.|

## Fixed-Width Integer Types

|Syntax / Code|What it does|
|---|---|
|`uint32_t x;`|Unsigned integer, exactly 32 bits. Range: 0 to about 4.29 billion. Needs `#include <cstdint>`.|
|`int32_t x;`|Signed integer, exactly 32 bits. Range: about -2.14 billion to 2.14 billion.|
|`uint64_t x;`|Unsigned integer, exactly 64 bits. Used when values can exceed the range of a normal int.|
|`int64_t x;`|Signed integer, exactly 64 bits. Same range as long long on most systems.|
|Why use these|A plain `int` can vary in size across systems. Fixed-width types guarantee the exact number of bits, which matters for bit manipulation problems and when a problem specifies a value range.|

## Pair

|Syntax / Code|What it does|
|---|---|
|`pair<int, int> p; p.first = 5; p.second = 10;`|Declares a pair and sets its two values separately.|
|`pair<int, int> p = {5, 10};`|Declares and initializes a pair in one line.|
|`pair<int, int> p = make_pair(5, 10);`|Alternative way to create a pair using a helper function.|
|`vector<pair<int, int>> v; v.push_back({1, 2});`|Creates a vector of pairs and adds a pair to it.|
|`int x = v[0].first; int y = v[0].second;`|Accesses the first and second values of a pair stored in a vector.|

## Vector Basics

|Syntax / Code|What it does|
|---|---|
|`vector<int> v(n);`|Creates a vector of size n, all elements initialized to 0.|
|`vector<int> v(n, -1);`|Creates a vector of size n, all elements initialized to -1.|
|`vector<vector<int>> grid(rows, vector<int>(cols, 0));`|Creates a 2D vector (grid) with the given rows and columns, all initialized to 0.|

## Notes

- Keep each new row short: the code on the left, a one-line explanation on the right.
- If a syntax mistake causes a bug, that goes in the separate Errors > Syntax notes, not here — this note is for correct usage reference only.