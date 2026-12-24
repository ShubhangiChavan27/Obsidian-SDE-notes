## Problem Statement

You have a circular `ring` of letters. A pointer sits at the "12:00" spot, which starts at `ring[0]`. To spell each letter of `key`:

1. Rotate the ring (clockwise or anticlockwise, 1 step per move) until that letter is at 12:00.
2. Press the button (1 step).

Return the **minimum total steps** to spell the whole `key`.

## Input

- `ring`: lowercase string, length 1 to 100 (call it `n`)
- `key`: lowercase string, length 1 to 100 (call it `m`)
- `key` can always be spelled.

## Output

- One integer: the minimum number of steps (rotations + presses).

```
ring = "godding", key = "gd"  → 4
ring = "godding", key = "godding" → 13
```

## Pattern

- **DP over (key index, ring position)**
- A **circular distance** problem on top of it
- Memory line: _"Same letter can sit at many places. Try each place, keep the cheapest."_

## Logic (one line)

> For each key letter, try every ring spot that has that letter. Cost to reach it = shorter way round + 1 press. Keep the best total.

## Data Structure

- `vector<vector<int>> pos(26)`: `pos[c]` = all ring indices holding letter `c`
- `vector<int> prev, cur` (size `n`): best cost to be **standing at ring index p** after spelling the key so far
- `INF`: marks "can't be here"

## Hints to Solve

1. The ring is a circle. Moving from `left` to `right` costs `min(|left-right|, n-|left-right|)`.
2. A letter may appear many times, so the closest one is **not always the best** choice. A farther one may set up cheaper later moves.
3. So the state is: _which key letter am I on, and where is the ring now?_
4. Each press costs exactly 1, so total presses are always `m`. Only rotations are being minimised.
5. Only ring positions that hold `key[k]` are valid states for stage `k`.

## Approach on Paper

1. Start: ring at index 0, cost 0.
2. For key letter `k`, look at each index `right` where `ring[right] == key[k]`.
3. Come from every earlier valid index `left`:  
    `cost = prev[left] + circularDist(left, right) + 1`
4. `cur[right]` = the smallest such cost.
5. Move on: `prev = cur`.
6. The answer is the smallest value in `prev` after the last letter.

```
ring = godding   (indices 0..6)
g at {0,6}   o at {1}   d at {2,3}   i at {4}   n at {5}

key "g" : cur[0]=1   cur[6]=2
key "d" : cur[2]=4   cur[3]=5   → answer 4
```

> **Circle trick:** if two indices are `diff` apart in a straight line, going the other way costs `n - diff`. Take the smaller.

## Logic (step by step)

- **State:** `cur[right]` = min steps to have spelled `key[0..k]` with the ring resting at index `right`
- **Start:** `prev[0] = 0`, everything else is `INF`
- **Transition:** for each `right` in `pos[key[k]]` and each `left` with `prev[left] != INF`:
    - `diff = abs(left - right)`
    - `dist = min(diff, n - diff)`
    - `cur[right] = min(cur[right], prev[left] + dist + 1)`
- **Answer:** `min(prev)` after all `m` letters

## Memorisation Steps

Remember **"P-D-M-S"**: _Positions, Distance, Min, Slide._

1. **P**ositions: store where each letter lives in the ring
2. **D**istance: circular `min(diff, n - diff)`
3. **M**in: for each target spot, take the minimum over all previous spots, then add 1 for the press
4. **S**lide: `prev = cur`, then go to the next key letter

## Common Mistakes

- Picking the **nearest** matching letter each time (greedy). It can fail.
- Forgetting the circle, using only `abs(left - right)`.
- Forgetting the **+1** press for each key letter.
- Starting at the wrong place. The start is index `0`, cost `0`.
- Not using `INF`, so you treat unreachable positions as free.
- Adding to `INF`, which overflows. Skip those with `continue`.
- Returning `cur[0]` or `prev[n-1]` instead of the **minimum over all** positions.

## Code (C++), Optimised: Rolling DP over key

```cpp
class Solution {
public:
    int findRotateSteps(string ring, string key) {
        int n = ring.size(), m = key.size();
        const int INF = 1e9;

        vector<vector<int>> pos(26);
        for (int idx = 0; idx < n; idx++) {
            pos[ring[idx] - 'a'].push_back(idx);
        }

        vector<int> prev(n, INF);
        prev[0] = 0;                              // start at index 0, cost 0

        for (int k = 0; k < m; k++) {
            vector<int> cur(n, INF);
            for (int right : pos[key[k] - 'a']) { // where key[k] sits
                for (int left = 0; left < n; left++) {
                    if (prev[left] == INF) continue;
                    int diff = abs(left - right);
                    int dist = min(diff, n - diff);
                    cur[right] = min(cur[right], prev[left] + dist + 1);
                }
            }
            prev = cur;                           // slide
        }
        return *min_element(prev.begin(), prev.end());
    }
};
```

## Code (C++), Simpler: Plain Recursion (brute force)

```cpp
class Solution {
    vector<vector<int>> pos;
    int n, m;

    // min steps to spell key[k..m) when ring is resting at index 'left'
    int solve(const string& key, int k, int left) {
        if (k == m) return 0;
        int best = INT_MAX;
        for (int right : pos[key[k] - 'a']) {
            int diff = abs(left - right);
            int dist = min(diff, n - diff);
            best = min(best, dist + 1 + solve(key, k + 1, right));
        }
        return best;
    }

public:
    int findRotateSteps(string ring, string key) {
        n = ring.size();
        m = key.size();
        pos.assign(26, {});
        for (int idx = 0; idx < n; idx++) pos[ring[idx] - 'a'].push_back(idx);
        return solve(key, 0, 0);
    }
};
```

This is correct, but it re-solves the same `(k, left)` pair many times. If the same letter fills the ring, it takes about n^m calls. Adding `memo[k][left]` turns it into top-down DP with the same cost as the optimised one.

## Complexity

`n = ring.length`, `m = key.length`

|Version|Time|Space|
|---|---|---|
|Rolling DP|O(m · n²) worst case, since each letter has at most `n` spots and we scan `n` previous spots|O(n)|
|Brute force|O(nᵐ) worst case|O(m) recursion|

With `n, m ≤ 100`, the DP is about 10⁶ operations.

## Dry Run

`ring = "godding"`, `key = "gd"`, `n = 7`

`pos`: g → {0, 6}, d → {2, 3}

**Start:** `prev[0] = 0`, all others `INF`

**k = 0, letter 'g'**

|right|left|diff|dist|cost|
|---|---|---|---|---|
|0|0|0|0|0 + 0 + 1 = **1**|
|6|0|6|min(6, 1) = 1|0 + 1 + 1 = **2**|

`cur[0] = 1`, `cur[6] = 2`

**k = 1, letter 'd'**

|right|left|diff|dist|cost|
|---|---|---|---|---|
|2|0|2|2|1 + 2 + 1 = 4|
|2|6|4|min(4, 3) = 3|2 + 3 + 1 = 6|
|3|0|3|min(3, 4) = 3|1 + 3 + 1 = 5|
|3|6|3|3|2 + 3 + 1 = 6|

`cur[2] = 4`, `cur[3] = 5`

**Answer:** `min(4, 5) = 4` ✔

## Possible Interview Questions

1. **Why not greedy (nearest letter)?** A nearer spot can make later letters farther. Only trying all spots keeps the best overall.
2. **Why is the state `(k, position)`?** The cost of the future depends only on which letter is next and where the ring rests, not on how we got there.
3. **How do you handle the circle?** `dist = min(diff, n - diff)`.
4. **Why does the answer always include `m` presses?** Each key letter needs exactly one press, so only the rotations vary.
5. **Why use `pos[]` lists?** It skips ring indices that don't match, so we only visit useful states.
6. **Can it be top-down?** Yes. Use `memo[k][left]` with the recursion above.
7. **Can we cut the inner scan?** Yes. Only loop `left` over `pos[key[k-1]]`, since only those can be valid previous positions.
8. **Space optimisation?** Keep only `prev` and `cur`, which is O(n).
9. **What if the key had a letter missing from the ring?** `pos` would be empty. Return `-1`, or reject it up front.