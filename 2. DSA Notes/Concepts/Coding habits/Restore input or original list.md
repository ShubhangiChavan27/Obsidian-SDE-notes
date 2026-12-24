[[3. Palindrome Linked List]]

We restore the list so the function does not damage the input. It is not needed to get the right answer, so many platforms accept the code without it. But it is good practice, for these reasons.

**1. The list is broken after the reversal.**  
Take `head = [1, 2, 2, 1]`. After we reverse the second half, the links look like this:

- From the head: `N0 (1) -> N1 (2) -> N2 (2) -> null`
- `N3 (1)` points to `N2`, but no node points to `N3`

If we walk from `head`, we get `1 -> 2 -> 2`. The last node (1) is lost. The caller gave us `[1, 2, 2, 1]` and gets back a list that is different.

**2. A function that only checks something should not change the data.**  
The function is called `isPalindrome`. It answers a question with true or false. The caller does not expect the list to be modified. If the caller prints the list or uses it after the call, a broken list gives wrong output.

**3. Other code or threads may use the same list.**  
In a real program, the same list may be read somewhere else. A temporary change can cause wrong results or crashes there.

**4. Interviewers often ask about it.**  
After you give the O(1) space solution, a common follow-up is: "Does your code change the input?" If you restore the list, you already have the answer.

**How we restore it:**  
We reverse the second half once more and attach it back:

```cpp
firstHalfEnd->next = reverseList(secondHalfHead);
```

Reversing twice gives the original order. So `[1, 2]` and the reversed half `[1, 2]` become `[1, 2]` and `[2, 1]` again, joined as `[1, 2, 2, 1]`.

**When you can skip it:**  
==🟡If the problem statement says you may modify the list==, or you are only practising on a platform that does not check the list afterwards, you can remove that line. The result is the same. In an interview, I suggest you keep it, or at least say that you know about it.