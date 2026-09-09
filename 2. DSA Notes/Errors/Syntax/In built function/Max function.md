
## Error

codefile.h: In member function ‘int Subarray::maxLen(std::vector<int>)’: codefile.h:16:28: error: ‘maximum’ was not declared in this scope maxSum=maximum(currentSum,maxSum);

## Original mistake

`maxSum=maximum(currentSum,maxSum);`

## Correct Code
`maxSum=max(currentSum,maxSum);`

- The built-in function to find the maximum value in C++ is **`std::max()`**, which is ==defined inside the **`<algorithm>` header file**==.