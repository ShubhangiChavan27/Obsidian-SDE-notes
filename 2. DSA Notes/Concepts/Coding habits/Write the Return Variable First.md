### The Problem

Forgetting what exactly needs to be returned partway through solving a problem. This leads to confusion mid-code — computing values but losing track of which one is the actual answer.

### The Fix

Before writing the logic, write the return variable first — name it clearly and declare it at the top, even before it's fully computed. This keeps the goal visible throughout the function.

### Simple Example

```cpp
// Unclear — what am I even building toward?
vector<vector<int>> solve(vector<vector<int>> input) {
    int row = input.size();
    int column = input[0].size();
    // ... lots of logic ...
    // by the end, easy to lose track of what to return
}

// Clear — the answer variable is visible from the start
vector<vector<int>> solve(vector<vector<int>> input) {
    int row = input.size();
    int column = input[0].size();

    vector<vector<int>> output(row, vector<int>(column));   // <-- this is what I return, decided upfront

    // ... now all logic is clearly working toward filling "output" ...

    return output;
}
```

### The Habit

1. Read the problem, identify what the return type/shape should be.
2. Declare that variable immediately, with a clear name (`output`, `result`, `answer` — not `temp` or `x`).
3. Write `return <variable>;` ==right after declaring it, even before the logic is filled in, as a placeholder to keep the target in sight.==
4. Then fill in the logic to compute that variable.

### Quick Checklist Before Coding

- [ ] Have I declared the variable I will return, with a clear name?
- [ ] Have I written the `return` statement early, before finishing the logic?
- [ ] Does every part of my logic clearly work toward filling that one variable?

### Related

- [[Always Assign the Output in Every Branch]] — once the return variable is clear, make sure it's actually assigned in every branch
- [[presize vs empty]] — related mistake from the same code