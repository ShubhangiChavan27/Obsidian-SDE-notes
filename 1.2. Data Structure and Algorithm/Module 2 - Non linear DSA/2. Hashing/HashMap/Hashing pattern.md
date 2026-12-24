## Group 1: Prefix sum with a map (subarray sums)

Keep a running sum. Store each running sum in a map. At each position, look for `runningSum - target` in the map.

|Order|Problem|Level|What the map stores|
|---|---|---|---|
|1|#2 Zero Sum Subarray (True/False)|Easy|Whether the running sum was seen before|
|2|#2 Zero Sum Subarrays (Count)|Medium|How many times each running sum was seen|
|3|#3 Largest Subarray with 0 Sum|Medium|The first index of each running sum|
|4|#1 Subarray Sum Equals K|Medium|How many times each running sum was seen|
|5|#11 Longest Subarray with Sum K|Medium|The first index of each running sum|

Learn this group first. The five problems use the same idea. The target is 0 in the first three and K in the last two. Two of them count subarrays, so the map stores a count. Two ask for the longest subarray, so the map stores the first index.

## Group 2: Count how many times something appears

|Order|Problem|Level|Note|
|---|---|---|---|
|1|#5 Valid Anagram|Easy|Count the letters in both strings and compare|
|2|#8 Count Right-Angled Triangles|Medium|Count the points in each row and in each column|
|3|#9 Sudoku Board Validation|Medium|Keep a set of seen numbers for each row, column and box|
|4|#10 Top K Frequent Elements|Medium|Count each number, then take the k largest counts|

## Group 3: Sets for sequences

|Order|Problem|Level|Note|
|---|---|---|---|
|1|#6 Consecutive Array Elements|Easy to Medium|Put all numbers in a set and check that the sequence has no gaps|
|2|#4 Longest Consecutive Sequence|Medium|Start counting only from a number whose previous number is not in the set|

## Group 4: Sliding window with a map

|Order|Problem|Level|Note|
|---|---|---|---|
|1|#7 Longest Substring Without Repeating Characters|Medium|Store the last index of each character and move the left side of the window past a repeat|

## Group 5: Different ideas

|Order|Problem|Level|Note|
|---|---|---|---|
|1|#13 Set Matrix Zeroes|Medium|Remember which rows and columns have a zero, then fill them|
|2|#12 Find Pairs Whose Sums Already Exist in the Array|Medium|Check each pair sum with a lookup|
|3|#15 Max Points on a Line|Hard|Use the slope between two points as the key|
|4|#14 Palindrome Pairs|Hard|Look up the reverse of each word, or of its parts|

## Which to learn first

1. All of Group 1. It has five problems from one idea.
2. #5 Valid Anagram and #10 Top K Frequent Elements.
3. #4 Longest Consecutive Sequence.
4. #7 Longest Substring Without Repeating Characters.
5. Skip #14 and #15 for now. They are hard and have the least chance of being asked.

Notes:

- The name of #12 is cut off in your screenshot, so its level is my guess.
- Levels for #2, #3, #6, #8 and #11 are my estimates. The other levels are the ones I know from LeetCode.
- I left out "Array vs Map for Frequency Counting" because it is a note, not a problem.