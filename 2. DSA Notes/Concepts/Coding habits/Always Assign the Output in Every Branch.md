### The Mistake (from Update Matrix problem)

```cpp
if(input[i][j]==0) minDistance=0;
else{
    // ... calculate minDistance ...
    output[i][j]=minDistance;   // assignment is ONLY here, inside else
}
```

Here, `output[i][j] = minDistance` is written only inside the `else` block. So when `input[i][j] == 0`, `output[i][j]` never gets explicitly set.

### Why It Still "Worked" Here

It happened to give the right answer only because:

- `output` is created as `vector<vector<int>> output(row, vector<int>(column));`
- A freshly sized vector like this is **default-initialized to 0**
- Since the correct answer for this case is also `0`, the bug stayed hidden

This is luck, not correct logic. If the expected value in that branch were anything other than the default (0), the code would silently give the wrong answer.

### The Lesson

Whenever you calculate a value inside an `if/else`, **assign it to the output in every branch**, not just one.

### Simple Example

```cpp
// Risky — relies on default value
vector<int> result(n);   // default-initialized to 0
if(condition)
    result[i] = 5;
// if condition is false, result[i] stays 0 "by accident"

// Safe — explicit in every branch
if(condition)
    result[i] = 5;
else
    result[i] = 0;   // written on purpose, not left to default
```

### Quick Checklist Before Submitting

- [ ] Does every `if` branch assign to the output?
- [ ] Does every `else` branch assign to the output?
- [ ] Am I depending on a default value without realizing it?

### Related

- [[Write the Return Variable First]] — declaring the return variable clearly upfront helps avoid this mistake
- [[presize vs empty]] — a second mistake found in the same code
