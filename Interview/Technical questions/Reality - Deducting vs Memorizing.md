for DSA interview do people by heart all the interview coding problems or can they deduce the answer on spot...

No candidate deductions every solution entirely from scratch under high-pressure, 45-minute interview conditions, nor do successful candidates simply memorize solutions word-for-word.

Instead, candidate performance relies on **pattern recognition and building-block synthesis**.

Here is how candidates actually navigate DSA interviews:

#### 1. Why Pure Memorization Fails

- **Slight Twists Break It:** Interviewers frequently alter constraints or requirements (e.g., changing "Find the shortest path" to "Find the shortest path with at most $K$ stops"). If you memorized a specific solution, a minor tweak can derail you.
    
- **Lack of Explanation:** Interviewers care as much about your reasoning process as the final code. If you jump straight to optimal code without explaining how you got there, it raises red flags about dry memorization.
    
- **Scale Issue:** There are thousands of LeetCode problems. Memorizing code for all of them is practically impossible.

#### 2. Why Pure Deduction Is Unrealistic

Algorithms like **Dijkstra's Shortest Path**, **Kadane's Algorithm**, or **Floyd's Cycle Finding** t==🟡ook computer scientists months or years to invent and publish==. Expecting anyone to derive these concepts from ==🟡first principles in 30 minutes without prior exposure is unreasonable.==

#### 3. What Actually Happens: Pattern Synthesis

Top candidates memorize the **core templates, paradigms, and data structures**, then use **deductive reasoning to bridge the gap** for the specific problem at hand.

---

No, you do not need to memorise every formula or tricky condition. Smallest Good Base is a rare, hard problem, and most interviews ask medium problems. For a problem like that, understanding it once is enough.

**What to learn by heart**

Learn the **pattern and its template**, not the problem. For example:
- 0/1 knapsack: a 1D array, with a backward inner loop.
- Binary search on the answer: a low and high range, and a check function.
- Sliding window: expand the right side, shrink the left side.

There are only about 15 patterns: arrays and hashing, two pointers, sliding window, binary search, stack, linked list, trees, graphs (BFS and DFS), heap, backtracking, DP, greedy, intervals, bit manipulation, and basic math.

**How many problems**

A realistic number is about ==🟡**150 to 200 good problems**==, which is 8 to 12 for each pattern. Most people start to recognise a pattern after 5 to 8 problems of that type. After that, a new problem feels like one you have seen before.

**How to practise each problem**

1. Try it yourself for 20 to 30 minutes.
2. If you are stuck, read the idea (not the code), and try again.
3. After 3 to 4 days, solve the same problem again on a blank page.
4. Write one line in your note: "This is a ___ pattern because ___."

The last step is the most important. It trains you to recognise the pattern, which is the skill that helps in an interview.