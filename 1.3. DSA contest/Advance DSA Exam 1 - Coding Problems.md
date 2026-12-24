
Language: C++. Every code block needs these two lines at the top:

```cpp
#include <bits/stdc++.h>
using namespace std;
```

Problems in this note:

1. First Unique Character in a String (Easy)
2. Pair in Array Whose Sum Exists in Array (Easy to Medium)
3. Kth Largest Element (Easy to Medium)
4. Array Pairs Divisible by K (Medium)
5. Daily Temperatures (Medium)
6. Evaluate Reverse Polish Notation (Easy)
7. Longest Perimeter Triangle (Easy to Medium)

Note: for problems 2 and 4, I wrote the most common version of the statement. Please compare it with the real statement from your exam.

---

## 1. First Unique Character in a String

### Problem

Given a string, return the index of the first character that appears only once. If there is none, return -1.

### Logic

1. Count how many times each character appears (hash map).
2. Go through the string from left to right again.
3. The first character with count 1 is the answer.

We need two passes because we can know that a character is unique only after we have seen the whole string.

### Code

```cpp
int firstUniqChar(string s) {
    unordered_map<char, int> charCount;

    // Pass 1: count every character
    for (char ch : s) {
        charCount[ch]++;
    }

    // Pass 2: find the first character with count 1
    for (int i = 0; i < (int)s.size(); i++) {
        if (charCount[s[i]] == 1) {
            return i;
        }
    }
    return -1; // no unique character
}
```

### Dry run

Input: `s = "loveleetcode"`

Pass 1 counts: l=2, o=2, v=1, e=4, t=1, c=1, d=1

|i|s[i]|count|Action|
|---|---|---|---|
|0|l|2|not unique, continue|
|1|o|2|not unique, continue|
|2|v|1|unique, return 2|

Output: 2

### Complexity

Time O(n). Space O(1) because the alphabet size is fixed.

---

## 2. Pair in Array Whose Sum Exists in Array

### Problem (my assumption)

Return the pairs of values (nums[i], nums[j]) with i < j, where nums[i] + nums[j] is also a value in the array. If your statement asks for only one pair, return it at the first match. If it asks only for a count, count instead of storing the pairs.

### Three approaches

|Approach|Time|Extra space|Idea|
|---|---|---|---|
|A. Brute force|O(n cubed)|O(1)|For each pair, scan the whole array to look for the sum|
|B. Hash set (the improvement)|O(n squared)|O(n)|For each pair, look for the sum in a set in O(1)|
|C. Sort and two pointers|O(n squared)|O(1)|For each possible sum value, find the pairs with two pointers|

Honest note: when you must list all pairs, O(n squared) is already the best simple answer, because there can be about n squared / 2 pairs. Even to only check if one such pair exists, no simple method faster than O(n squared) is known (it is close to the 3Sum problem). So B or C is the answer to give.

### Logic of B (hash set)

1. Put all values in a set. Looking up "is this value in the array" is then O(1).
2. Try every pair (i, j) with i < j.
3. If the sum of the pair is in the set, save the pair (nums[i], nums[j]).

### Code A: brute force (for understanding only)

```cpp
vector<vector<int>> findPairsBruteForce(vector<int>& nums) {
    int n = nums.size();
    vector<vector<int>> validPairs;

    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            int pairSum = nums[i] + nums[j];

            // Third loop: scan the whole array for the sum
            bool sumFound = false;
            for (int k = 0; k < n; k++) {
                if (nums[k] == pairSum) {
                    sumFound = true;
                    break;
                }
            }
            if (sumFound) {
                validPairs.push_back({nums[i], nums[j]});
            }
        }
    }
    return validPairs;
}
```

### Code B: hash map or set (use this in the exam)

Yes, this is the same idea as your solution. One difference is that it uses a hash set, and you used a map. Both give a fast lookup, so the logic is the same.

```cpp
vector<vector<int>> findPairsWithHashSet(vector<int>& nums) {
    unordered_set<int> valuesInArray(nums.begin(), nums.end());
    int n = nums.size();
    vector<vector<int>> validPairs;

    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            int pairSum = nums[i] + nums[j];

            // Is this sum already a value in the array?
            if (valuesInArray.count(pairSum)) {
                validPairs.push_back({nums[i], nums[j]});
            }
        }
    }
    return validPairs;
}
```

### Logic of C (sort and two pointers)

1. Sort a copy of the array.
2. Every distinct value in the array is a possible target sum.
3. For each target, put one pointer at the start and one at the end.
4. If the two values add up to the target, save the pair and move both pointers. If the sum is too small, move left forward. If it is too big, move right back.

### Code C: sort and two pointers

```cpp
vector<vector<int>> findPairsWithTwoPointers(vector<int>& nums) {
    vector<int> sortedNums = nums;
    sort(sortedNums.begin(), sortedNums.end());
    int n = sortedNums.size();
    vector<vector<int>> validPairs;

    for (int t = 0; t < n; t++) {
        // Skip a repeated target value
        if (t > 0 && sortedNums[t] == sortedNums[t - 1]) continue;

        int targetSum = sortedNums[t];
        int left = 0;
        int right = n - 1;

        while (left < right) {
            int currentSum = sortedNums[left] + sortedNums[right];
            if (currentSum == targetSum) {
                validPairs.push_back({sortedNums[left], sortedNums[right]});
                left++;
                right--;
            } else if (currentSum < targetSum) {
                left++;   // need a bigger sum
            } else {
                right--;  // need a smaller sum
            }
        }
    }
    return validPairs;
}
```

Caution: if the array has repeated values, C can list fewer pairs than A and B, because A and B count every pair of positions. For an array with all different values, all three give the same pairs.

### Dry run (approach B)

Input: `nums = [1, 2, 3, 5]`, set = {1, 2, 3, 5}

|Pair|Sum|In set?|Saved pairs|
|---|---|---|---|
|(1, 2)|3|yes|[1, 2]|
|(1, 3)|4|no|[1, 2]|
|(1, 5)|6|no|[1, 2]|
|(2, 3)|5|yes|[1, 2], [2, 3]|
|(2, 5)|7|no|[1, 2], [2, 3]|
|(3, 5)|8|no|[1, 2], [2, 3]|

Output: `[[1, 2], [2, 3]]`

### Dry run (approach C)

Sorted array: `[1, 2, 3, 5]`

|Target|Pointer steps|Result|
|---|---|---|
|1|1+5=6 too big, 1+3=4 too big, 1+2=3 too big, pointers meet|no pair|
|2|1+5=6 too big, 1+3=4 too big, 1+2=3 too big, pointers meet|no pair|
|3|1+5=6 too big, 1+3=4 too big, 1+2=3 equal|save [1, 2]|
|5|1+5=6 too big, 1+3=4 too small, 2+3=5 equal|save [2, 3]|

Output: `[[1, 2], [2, 3]]` (same as B)

### Complexity

- A: time O(n cubed), space O(1)
- B: time O(n squared), space O(n)
- C: time O(n squared), space O(1) extra (not counting the sorted copy and the output)

---

## 3. Kth Largest Element

### Problem

Return the kth largest element of the array (k = 1 means the largest).

### Logic

1. Sort the array in ascending order.
2. The largest is at the last index (n - 1), the 2nd largest at n - 2, so the kth largest is at index n - k.

This is the correction you found: the index is `n - k`, not `n - k - 1`.

### Code

```cpp
int findKthLargest(vector<int>& nums, int k) {
    sort(nums.begin(), nums.end()); // ascending order
    int n = nums.size();
    return nums[n - k];             // kth from the end
}
```

### Better version (min-heap of size k)

```cpp
int findKthLargestHeap(vector<int>& nums, int k) {
    // Min-heap keeps only the k largest values seen so far
    priority_queue<int, vector<int>, greater<int>> minHeap;

    for (int value : nums) {
        minHeap.push(value);
        if ((int)minHeap.size() > k) {
            minHeap.pop(); // remove the smallest
        }
    }
    return minHeap.top(); // smallest of the k largest = kth largest
}
```

### Dry run

Input: `nums = [3, 2, 1, 5, 6, 4]`, k = 2

Sorting gives `[1, 2, 3, 4, 5, 6]`, n = 6. Index = n - k = 6 - 2 = 4. nums[4] = 5.

Output: 5

### Complexity

Sorting: time O(n log n), space O(1). Heap: time O(n log k), space O(k).

---

## 4. Array Pairs Divisible by K

### Problem (my assumption)

Can the array be split into pairs so that the sum of every pair is divisible by k? (The array length is even.)

### Logic

Two numbers a and b have a sum divisible by k when (a mod k) + (b mod k) is k, or 0.

1. Count how many numbers have each remainder (use a count array of size k).
2. Negative numbers: fix the remainder with `((x % k) + k) % k`.
3. Remainder 0 numbers pair with each other, so their count must be even.
4. A number with remainder r needs a partner with remainder k - r, so count[r] must be equal to count[k - r].
5. If r equals k - r (this happens only when k is even and r = k / 2), those numbers pair with each other, so their count must be even.

Two pointers do not fit here, because pairing depends on remainders, not on the order of the numbers.

### Code

```cpp
bool canArrange(vector<int>& arr, int k) {
    vector<int> remainderCount(k, 0);

    // Count each remainder (handle negative numbers)
    for (int value : arr) {
        int remainder = ((value % k) + k) % k;
        remainderCount[remainder]++;
    }

    // Remainder 0 numbers pair among themselves
    if (remainderCount[0] % 2 != 0) return false;

    // Check each remainder with its partner
    for (int r = 1; r <= k / 2; r++) {
        if (r == k - r) {
            // Middle remainder pairs with itself
            if (remainderCount[r] % 2 != 0) return false;
        } else {
            if (remainderCount[r] != remainderCount[k - r]) return false;
        }
    }
    return true;
}
```

### Dry run

Input: `arr = [9, 5, 7, 3]`, k = 6

Remainders: 9 % 6 = 3, 5 % 6 = 5, 7 % 6 = 1, 3 % 6 = 3

remainderCount: index 1 = 1, index 3 = 2, index 5 = 1, all others 0.

|Check|Result|
|---|---|
|count[0] = 0, even|ok|
|r = 1, partner 5: count 1 and 1|equal, ok|
|r = 2, partner 4: count 0 and 0|equal, ok|
|r = 3, partner 3 (same): count 2|even, ok|

Output: true (pairs: 9 + 3 = 12 and 5 + 7 = 12)

### Complexity

Time O(n + k). Space O(k).

---

## 5. Daily Temperatures

### Problem

For each day, find how many days you must wait for a warmer temperature. If there is none, the answer is 0.

### Logic

1. Keep a stack of indices of days that are still waiting for a warmer day.
2. The temperatures of the days in the stack are in decreasing order from bottom to top (this is called a monotonic stack).
3. For each new day i: while the stack is not empty and today is warmer than the day on top, pop that day and set its answer to i minus that day's index.
4. Push today's index.
5. Days that remain in the stack never found a warmer day, so their answer stays 0.

### Code

```cpp
vector<int> dailyTemperatures(vector<int>& temperatures) {
    int n = temperatures.size();
    vector<int> daysToWait(n, 0);  // default answer is 0
    stack<int> waitingDays;        // indices of days waiting for a warmer day

    for (int today = 0; today < n; today++) {
        // Today is warmer than the waiting day on top: answer found
        while (!waitingDays.empty() &&
               temperatures[today] > temperatures[waitingDays.top()]) {
            int earlierDay = waitingDays.top();
            waitingDays.pop();
            daysToWait[earlierDay] = today - earlierDay;
        }
        waitingDays.push(today);
    }
    return daysToWait;
}
```

### Dry run

Input: `temperatures = [73, 74, 75, 71, 69, 72, 76, 73]`

|today|temp|Stack before (indices)|Action|Stack after|
|---|---|---|---|---|
|0|73|[]|push 0|[0]|
|1|74|[0]|74 > 73: ans[0] = 1; push 1|[1]|
|2|75|[1]|75 > 74: ans[1] = 1; push 2|[2]|
|3|71|[2]|71 < 75: push 3|[2, 3]|
|4|69|[2, 3]|69 < 71: push 4|[2, 3, 4]|
|5|72|[2, 3, 4]|72 > 69: ans[4] = 1; 72 > 71: ans[3] = 2; 72 < 75, stop; push 5|[2, 5]|
|6|76|[2, 5]|76 > 72: ans[5] = 1; 76 > 75: ans[2] = 4; push 6|[6]|
|7|73|[6]|73 < 76: push 7|[6, 7]|

Indices 6 and 7 stay in the stack, so their answers are 0.

Output: `[1, 1, 4, 2, 1, 1, 0, 0]`

### Complexity

Time O(n), because each index is pushed once and popped once. Space O(n).

---

## 6. Evaluate Reverse Polish Notation

### Problem

Evaluate an expression where the operator comes after its two numbers, for example `["2","1","+","3","*"]` means (2 + 1) * 3. Division cuts the result towards zero.

### Logic

1. Go through the tokens from left to right.
2. If the token is a number, push it on the stack.
3. If the token is an operator, pop two numbers. The first one popped is the right number, the second one is the left number.
4. Calculate `left operator right` and push the result back.
5. At the end, the only value in the stack is the answer.

The order matters for minus and divide: it is `left - right`, not `right - left`.

Careful: a token like `"-11"` is a number, and `"-"` is an operator. So check for the operator as a full token and not by its first character.

### Code

```cpp
int evalRPN(vector<string>& tokens) {
    stack<int> operands;

    for (const string& token : tokens) {
        if (token == "+" || token == "-" || token == "*" || token == "/") {
            // First pop is the RIGHT number, second pop is the LEFT number
            int rightNumber = operands.top(); operands.pop();
            int leftNumber = operands.top(); operands.pop();

            int result = 0;
            if (token == "+") result = leftNumber + rightNumber;
            else if (token == "-") result = leftNumber - rightNumber;
            else if (token == "*") result = leftNumber * rightNumber;
            else result = leftNumber / rightNumber; // C++ cuts towards zero

            operands.push(result);
        } else {
            operands.push(stoi(token)); // token is a number
        }
    }
    return operands.top();
}
```

### Dry run

Input: `tokens = ["4", "13", "5", "/", "+"]` (this means 4 + (13 / 5))

|Token|Action|Stack (bottom to top)|
|---|---|---|
|4|push 4|[4]|
|13|push 13|[4, 13]|
|5|push 5|[4, 13, 5]|
|/|right = 5, left = 13, 13 / 5 = 2, push 2|[4, 2]|
|+|right = 2, left = 4, 4 + 2 = 6, push 6|[6]|

Output: 6

### Complexity

Time O(n). Space O(n).

---

## 7. Longest Perimeter Triangle

### Problem

Given side lengths, return the largest perimeter of a triangle with non-zero area made from three of them. If no triangle is possible, return 0.

### Logic

1. Three sides a <= b <= c form a triangle only when a + b > c (strictly greater).
2. Sort the array. Look at the largest side first.
3. For a chosen largest side c, the best chance to form a triangle is with the two sides just below it (they are the biggest possible a and b).
4. If those two do not work, no other pair works for this c, so move to the next smaller c.
5. The first valid group (from the largest side) gives the largest perimeter.

### Code

```cpp
int largestPerimeter(vector<int>& sides) {
    sort(sides.begin(), sides.end()); // ascending order
    int n = sides.size();

    // Start from the largest side and go down
    for (int i = n - 1; i >= 2; i--) {
        int smallSide = sides[i - 2];
        int middleSide = sides[i - 1];
        int largeSide = sides[i];

        // Triangle rule: the two smaller sides must be longer than the largest
        if (smallSide + middleSide > largeSide) {
            return smallSide + middleSide + largeSide;
        }
    }
    return 0; // no triangle possible
}
```

### Dry run

Input: `sides = [3, 6, 2, 3]`

After sorting: `[2, 3, 3, 6]`, n = 4.

|i|smallSide|middleSide|largeSide|smallSide + middleSide|Valid?|
|---|---|---|---|---|---|
|3|3|3|6|6|no, 6 is not greater than 6|
|2|2|3|3|5|yes, 5 > 3|

Output: 2 + 3 + 3 = 8

### Complexity

Time O(n log n) for the sort. Space O(1).

---

## What to remember from this exam

- Hash map problems (1, 2): you did well. Keep this strength.
- Stack problems (5, 6): these were the ones left unsolved. The pattern is: push, and pop when a rule is met.
- Index and boundary mistakes (problem 3, problem 4): always test with a tiny example by hand before you submit.