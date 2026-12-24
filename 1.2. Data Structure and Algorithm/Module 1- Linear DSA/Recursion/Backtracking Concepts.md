### Compare With Subsets

| Problem                 | Next call uses              | Reason                                                 |
| ----------------------- | --------------------------- | ------------------------------------------------------ |
| Subsets (78)            | `i + 1`                     | Each number is used once                               |
| Combination Sum (39)    | `i`                         | A number can be used again                             |
| Combination Sum II (40) | `i + 1` and skip duplicates | Each number is used once, and the array has duplicates |
### Compare With Earlier Problems

|Problem|Undo step needed?|Reason|
|---|---|---|
|Subsets (78)|Yes, `pop_back()`|`currentSubset` is passed by reference|
|Subset Sums|No|`currentSum` is passed by value|
|Generate Parentheses (22)|No|`currentString` is passed by value|