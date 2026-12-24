
**Link:** https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/ **Topic:** Sliding Window, Prefix Sum **Difficulty:** Medium

## Problem

Cards are in a row. Each card has points in `cardPoints`. In one step, you take one card from the start or from the end. You must take exactly `k` cards. Return the maximum total points.

Example: `cardPoints = [1,2,3,4,5,6,1]`, `k = 3` gives `12`.

## Review of Your Code

The main idea in your code is correct. Start with `k` cards from the left, then move one card at a time from the left side to the right side. There is one mistake.

**Mistake:** in the first loop you wrote `maxSum += leftSum;`. This adds up every prefix sum (1, then 1+2, then 1+2+3 ...). It should be only the sum of the first `k` cards.

```cpp
for(int i=0;i<k;i++){
    leftSum += cardPoints[i];
    maxSum += leftSum;      // WRONG: adds prefix sums again and again
}
```

Your code passes Example 1 only by luck, because the wrong starting value (10) is still smaller than the real answer (12). It fails here:

- Input: `cardPoints = [9,7,7,9,7,7,9]`, `k = 7`
- Expected: `55`
- Your code returns: `9+16+23+32+39+46+55 = 220`

Small cleanup: the variables `left` and `right` are never used. Remove them.

## Logic Explanation

In the sliding window loop, when you:

1. Remove a card from the left side
2. Add a card from the right side

We take exactly `k` cards, and each card comes from the start or from the end. So the cards we take are always:

- the first `i` cards, and
- the last `k - i` cards,

for some `i` from `0` to `k`.

Steps:

1. Take the first `k` cards. This is `i = k`. Save this sum as the best score so far.
2. Move one card at a time: remove the last card from the left group and add one card from the end of the array to the right group.
3. After each move, calculate the new total and keep the maximum.
4. After `k` moves, we have tried all `k + 1` ways.

We do not need to check every combination again. Each move changes the sum by only one subtract and one add.

## Corrected Code

```cpp
class Solution {
public:
    int maxScore(vector<int>& cardPoints, int k) {
        int totalCards = cardPoints.size();
        int leftSum = 0;    // sum of cards taken from the start
        int rightSum = 0;   // sum of cards taken from the end
        int bestScore = 0;  // maximum total found so far

        // Step 1: take the first k cards from the left
        for (int i = 0; i < k; i++) {
            leftSum += cardPoints[i];
        }
        bestScore = leftSum;  // this is one valid choice

        // Step 2: give back one left card, take one right card, repeat k times
        int rightIndex = totalCards - 1;  // next card to take from the end
        for (int leftIndex = k - 1; leftIndex >= 0; leftIndex--) {
            leftSum -= cardPoints[leftIndex];     // remove one card from the left group
            rightSum += cardPoints[rightIndex];   // add one card to the right group
            rightIndex--;

            bestScore = max(bestScore, leftSum + rightSum);
        }

        return bestScore;
    }
};
```

## Dry Run

Input: `cardPoints = [1,2,3,4,5,6,1]`, `k = 3`, `totalCards = 7`

**Step 1: first k cards**

|Action|leftSum|
|---|---|
|add cardPoints[0] = 1|1|
|add cardPoints[1] = 2|3|
|add cardPoints[2] = 3|6|

Now `bestScore = 6` (cards 1, 2, 3). `rightIndex = 6`.

**Step 2: move cards from left to right**

|leftIndex|leftSum after remove|rightSum after add|Total|bestScore|Cards taken|
|---|---|---|---|---|---|
|2|6 - 3 = 3|0 + cardPoints[6] = 1|4|6|1, 2 and 1|
|1|3 - 2 = 1|1 + cardPoints[5] = 7|8|8|1 and 6, 1|
|0|1 - 1 = 0|7 + cardPoints[4] = 12|12|12|5, 6, 1|

Final answer: `12`. This matches the expected output.

**Test with the case that broke the old code:** `[9,7,7,9,7,7,9]`, `k = 7`

- `leftSum = 55`, so `bestScore = 55`.
- Each later step moves one card from left to right, so the total stays `55`.
- Answer: `55`. Correct.

## Complexity

- **Time:** O(k). One loop to start, one loop to move cards.
- **Space:** O(1). Only a few variables.

## Key Points to Remember

- "Take from both ends, exactly k cards" means: first `i` cards plus last `k - i` cards.
- Start with all `k` cards on the left, then shift one card at a time to the right.
- Another way to see it: the cards we do not take form one continuous block of size `n - k` in the middle. Minimizing that block's sum gives the same answer.