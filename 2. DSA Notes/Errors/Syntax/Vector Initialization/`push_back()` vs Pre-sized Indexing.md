
**Topic:** Arrays/Vectors — C++ STL **Problem context:** [[Fizz Buzz]] (LeetCode)

## The rule

| Vector creation             | Type      | How to add              |
| --------------------------- | --------- | ----------------------- |
| `vector<string> answer;`    | empty     | `answer.push_back(...)` |
| `vector<string> answer(n);` | pre-sized | `answer[i] = ...`       |

**Never mix the two.**

## Why mixing breaks

```cpp
vector<string> answer(n);   // creates n empty strings: ["", "", "", "", ""]
answer.push_back("Fizz");   // adds AFTER the n existing elements
```

For `n = 5`, this produces 10 elements instead of 5:

```
["", "", "", "", "", "1", "2", "Fizz", "4", "Buzz"]
```

## Option 1 — `push_back()` (empty vector)

```cpp
class Solution {
public:
    vector<string> fizzBuzz(int n) {
        vector<string> answer;
        for (int i = 1; i <= n; i++)
        {
            if (i % 3 == 0 && i % 5 == 0)
                answer.push_back("FizzBuzz");
            else if (i % 3 == 0)
                answer.push_back("Fizz");
            else if (i % 5 == 0)
                answer.push_back("Buzz");
            else
                answer.push_back(to_string(i));
        }
        return answer;
    }
};
```

`vector<string> answer;` starts as `[]`, and each `push_back()` appends one element:

```
[] → ["1"] → ["1","2"] → ["1","2","Fizz"] → ...
```

## Option 2 — Pre-sized vector + indexing

```cpp
vector<string> answer(n);
// ... inside loop:
answer[i - 1] = "Fizz";
```

