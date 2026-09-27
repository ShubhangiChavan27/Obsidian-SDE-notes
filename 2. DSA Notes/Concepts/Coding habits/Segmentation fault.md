
A segmentation fault occurs when a program attempts to access a memory location that it is not allowed to access, which can happen for a variety of reasons. Here are key points to remember:

- **Common Causes**:
- Accessing an array out of bounds. ex. for (int i = n-1; i >= 0; i++)  //Error:  i++ instead of i--    [[8. Reverse a string]]
- Dereferencing a null or uninitialized pointer.
- Using a pointer after freeing it (dangling pointer).

- **Preventive Measures**:
- Always ensure that ==array indices are within valid bounds.==
- Initialize pointers before use and set them to `null` after freeing.
- Pay attention to loop conditions to avoid running past the allocated memory. Always double check that a ==counting loop is actually moving in the direction you intend==. (i++ or i--)

- **Example**:

If an array `arr` has a length of 5, accessing `arr[5]` or higher will cause a segmentation fault. Similarly, a loop that goes one step too far, such as `for (int i = 0; i <= 5; i++)`, will lead to accessing an invalid index.

- **Debugging Tips**:
- Use tools like `gdb` or Valgrind to track memory usage.
- Check for logical errors in loop conditions and pointer operations.

These notes can help remind you of the ==critical aspects of managing memory== in your code.