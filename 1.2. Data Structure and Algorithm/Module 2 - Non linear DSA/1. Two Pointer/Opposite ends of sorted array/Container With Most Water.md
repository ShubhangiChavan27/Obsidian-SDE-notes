## Problem

You are given an array `height` of length n. The ith line goes from (i, 0) to (i, height[i]). Choose two lines so that, with the x-axis, they hold the most water. Return that amount. The container cannot be slanted.

Example: `height = [1,8,6,2,5,4,8,3,7]` gives `49`.

## Problems in Your Code

1. `input[right-left]` is wrong. It should be `input[right]`.
2. The width is missing. Water = min(left height, right height) multiplied by (right - left).
3. The function has no `return ans;`. Without it, the result is undefined.
4. Small improvement: pass the vector as `const vector<int>&` so it is not copied.

## Logic Explanation

Water in a container = **width x shorter line**.

1. Start with the widest container: `left = 0` and `right = n - 1`.
2. Calculate the water for this pair and keep the maximum.
3. Move the pointer that points to the **shorter** line.
    - Why? The water is limited by the shorter line. If we move the taller line inward, the width becomes smaller and the height limit stays the same or gets worse. So the result cannot improve.
    - If we move the shorter line, we might find a taller line, so the result can improve.
4. Repeat until `left` and `right` meet.

Time complexity: O(n), because each pointer moves only one way. Space complexity: O(1).

## Correct Code

```cpp
class ContainerMostWater {
public:
    int solve(const vector<int>& heights) {
        int left = 0;
        int right = heights.size() - 1;
        int maxWater = 0;

        while (left < right) {
            int width = right - left;
            int shorterHeight = min(heights[left], heights[right]);
            int currentWater = width * shorterHeight;

            // keep the best answer so far
            maxWater = max(maxWater, currentWater);

            // move the pointer of the shorter line
            if (heights[left] < heights[right]) {
                left++;
            } else {
                right--;
            }
        }

        return maxWater;
    }
};
```

## Dry Run

Input: `heights = [1,8,6,2,5,4,8,3,7]`

|Step|left|right|heights[left]|heights[right]|width|water|maxWater|Move|
|---|---|---|---|---|---|---|---|---|
|1|0|8|1|7|8|8|8|left++ (1 is shorter)|
|2|1|8|8|7|7|49|49|right-- (7 is shorter)|
|3|1|7|8|3|6|18|49|right--|
|4|1|6|8|8|5|40|49|right-- (equal, so right moves)|
|5|1|5|8|4|4|16|49|right--|
|6|1|4|8|5|3|15|49|right--|
|7|1|3|8|2|2|4|49|right--|
|8|1|2|8|6|1|6|49|right--|

Now `right = 1`, so `left < right` is false and the loop stops.

Result: **49**