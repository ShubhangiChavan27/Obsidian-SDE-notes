Common Causes

A Time Limit Exceeded (TLE) error means the code produces correct output eventually, but takes too long on large inputs. It does not always mean the algorithm's chosen approach is wrong - sometimes the approach is fine but something in the implementation quietly makes it slower than intended.

### 1. Wrong Complexity for the Input Size

The most direct cause: choosing an algorithm whose growth rate is too slow for the given constraints.

- Nested loops over the input (O(n^2)) when n can be 10^5 or more usually needs an O(n log n) or O(n) approach instead.
- Checking all pairs, all subsets, or all permutations grows very fast (O(n^2), O(2^n), O(n!)) and only works for small n.
- **Check:** look at the input size limits in the problem. As a rough guide, O(n^2) is usually fine up to about n = 10^4, O(n log n) or O(n) is needed for n = 10^6 or higher.

### 2. Redundant Recomputation (Missing Memoization)

Recursive solutions - especially recursion that branches, like Fibonacci-style problems - can recompute the same subproblem many times.

- **Check:** if the same function call happens with the same arguments multiple times, an unmemoized recursive solution can blow up to exponential time even though the number of distinct subproblems is small.
- **Fix:** cache results (memoization) or convert to a bottom-up dynamic programming approach.

### 3. Algorithm Is Right, But Implementation Silently Degrades It

Sometimes the right algorithm is chosen (e.g. binary search, two pointers) but a small implementation mistake causes it to behave like a much slower algorithm on certain inputs, without changing the final answer.

- **Example seen before:** a binary search midpoint written as `low + (high - low/2)` instead of `low + (high - low)/2`. Operator precedence made `mid` equal `high` on many iterations instead of the true midpoint, so the search space shrank by 1 each round instead of by half - turning O(log n) into close to O(n).
- **Check:** trace the loop or recursion by hand on a small example and confirm the search space or workload actually shrinks the way the algorithm intends on every iteration - not just that the algorithm type is fast in theory.

### 4. Inefficient Data Structure Choice

Using a data structure with the wrong lookup/insert cost for how it is used.

- Searching for elements in a list/vector repeatedly (O(n) per lookup) when a hash set/map (O(1) average) would do.
- Repeated insertions at the front of a vector/array (O(n) each) when a deque or linked structure fits better.

### 5. Unnecessary Work Inside a Loop

- Recomputing something inside a loop that does not change between iterations (e.g. computing a size, a sum, or a condition that is loop-invariant).
- Using expensive operations (like string concatenation building a new string every time) inside a tight loop instead of a more efficient accumulator.

### 6. I/O Overhead (competitive programming judges)

- Using slow input/output methods (e.g. `cin`/`cout` without disabling synchronization with C's stdio) when reading or printing large volumes of data can itself cause TLE, even if the core algorithm is efficient.
- **Fix (C++):** add `ios_base::sync_with_stdio(false); cin.tie(NULL);` at the start of `main()`.

### General Debugging Approach for TLE

1. Confirm the algorithm's theoretical complexity matches what the input size requires.
2. If complexity looks right on paper, trace through the code by hand on a small case to check it behaves as intended on every step (not skipping halving, not repeating work).
3. Check for repeated recomputation that memoization could avoid.
4. Check whether a data structure swap would reduce lookup/insert cost.
5. Only after all of the above, consider I/O speed as a possible cause.