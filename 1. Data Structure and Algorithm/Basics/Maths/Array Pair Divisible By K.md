## Problem

Given an array `arr` of even length `n` and an integer `k`, divide the array into exactly `n / 2` pairs such that the sum of each pair is divisible by `k`. Return `true` if this is possible, `false` otherwise.

**Input 1:** arr = [1,2,3,4,5,10,6,7,8,9], k = 5
**Output 1:** true
Pairs: (1,9), (2,8), (3,7), (4,6), (5,10)

**Input 2:** arr = [1,2,3,4,5,6], k = 10
**Output 2:** false

## My original code — issues found

```cpp
class PairDivisibleByK {
public:
     bool solve(vector<int> input,int k) {
          int n=input.size();
          vector<pair<int,int>> kpair;
          int count=0;
          for(int i=0;i<n;i++){
               for(int j=i;j<n;j++){
                    if((input[i]+input[j])==k){
                         kpair.push_back({input[i],input[j]});
                         count++;
                    }
               }
          }
          if(count=n/2)  return true;
          else return false;
     }
};
```

**Issue 1 — Wrong condition (equality instead of divisibility)**
Error: ==lvalue== required as left operand of assignment
The task asks for the sum to be *divisible by* `k`, not *equal to* `k`. This line
```cpp
if((input[i]+input[j])==k)
```
should use the modulo operator:
```cpp
if((input[i] + input[j]) % k == 0)
```

**Issue 2 — Off-by-one: inner loop pairs an element with itself**
```cpp
for(int j=i;j<n;j++)
```
lets `j` equal `i`, so `input[i]` gets paired with itself. It should start at `i+1`:
```cpp
for(int j = i+1; j < n; j++)
```

**Issue 3 — Assignment instead of comparison**
```cpp
if(count=n/2)
```
This assigns `n/2` to `count` rather than comparing them. It should be:
```cpp
if(count == n/2)
```

**Issue 4 — The core logic problem: counting matches does not prove a valid pairing exists**
Even with the fixes above, looping through all `(i, j)` pairs and counting how many satisfy the condition does not confirm that the array can be split into `n/2` *disjoint* pairs covering every element. A single number could satisfy the condition with more than one partner, so `count == n/2` can be true or false without reflecting a real, valid grouping.

## Why binary search doesn't apply here

Binary search works when searching over a ==sorted, ordered range for a value or a threshold== — for example, finding a target in sorted data, or the smallest value that satisfies some condition. This problem is not a search over an ordered range. It is a ==**grouping/counting problem based on remainders**==, so binary search has no natural role here.

## Correct approach: remainder counting

Two numbers' sum is divisible by `k` ==exactly when their remainders (mod `k`) add up to `k`==, or both are `0`.

Steps:
1. Compute `arr[i] % k` for every element, and count how many elements fall into each remainder bucket (`0` to `k-1`).
2. Elements with remainder ==`0` can only pair with each othe==r, so their ==count must be even==.
3. If `k` is even, elements with remainder `k/2` can only pair with each other too, so their count must also be even.
4. For every other remainder `r`, the count of elements with remainder `r` must exactly equal the count of elements with remainder `k - r` (each one pairs with the other).
5. If all these checks pass, a valid pairing exists.

This takes a single pass through the array: O(n + k) time, O(k) space

## My code

```cpp
class PairDivisibleByK {
public:
     bool solve(vector<int> input,int k) {
          int n=input.size();
          vector<pair<int,int>> kpair;

          for(int i=0;i<k;i++){
               kpair[i].first=i;       //Remainder would be in range 0 to k-1
          }
          //Iterate over array and calculate remainder for each element
          for(int j=0;j<n;j++){
               int remainder=input[j]%k;
               if(input[j]<0) remainder +=k; //Handle negative number
               kpair[remainder].second++;  //Increment frequency of remainder
          }
          //Now check if all remainders can be paired correctly
          for(int m=0;m<k;m++){
               int rem=kpair[m].first;
               int frequency=kpair[m].second;
               int partner=k-rem;
               if(kpair[partner].second != frequency) return false;
    //Special case: remainder 0 must have an even count/freq to pair within itself
               if((rem==partner) && (frequency%2 !=0)) return false;
          }
     return true;
     }
};
```

## Bug 1: `kpair` is declared with no size

```cpp
vector<pair<int,int>> kpair;
for(int i=0;i<k;i++){
     kpair[i].first=i;
}
```

`vector<pair<int,int>> kpair;` creates an ==empty vector== — it has zero elements. Writing to `kpair[i]` when `i` is beyond the vector's real size is **undefined behavior**: the program ==accesses memory outside== what the vector actually owns. This can crash, or silently corrupt unrelated memory without any visible error. [[presize vs empty]]

**Fix:** give the vector `k` elements when it is created:

```cpp
vector<pair<int,int>> kpair(k, {0, 0});
```

This makes `kpair` start with `k` pairs, each `{0, 0}`, so writing to any index from `0` to `k-1` is safe.

## Bug 2: `partner = k - rem` can point outside the valid range

```cpp
int partner = k - rem;
```

Valid indices for `kpair` run from `0` to `k-1`. But when `rem = 0`, this line computes `partner = k`, which is one past the last valid index — another ==out-of-bounds access.==

**Fix:** wrap the result back into range with the modulo operator:

```cpp
int partner = (k - rem) % k;
```

Now when `rem = 0`: `partner = (k - 0) % k = 0`, so remainder 0 correctly maps to itself instead of to an invalid index.

## What was already correct

- The remainder calculation, including the negative-number handling, was correct.
- The frequency-matching check `kpair[partner].second != frequency` was correct.
- The self-pairing even-count check `(rem==partner) && (frequency%2 !=0)` was correct.

## Corrected code

```cpp
class PairDivisibleByK {
public:
     bool solve(vector<int> input, int k) {
          int n = input.size();
          vector<pair<int,int>> kpair(k, {0, 0});

          for (int i = 0; i < k; i++) {
               kpair[i].first = i;
          }

          for (int j = 0; j < n; j++) {
               int remainder = input[j] % k;
               if (input[j] < 0) remainder += k;
               kpair[remainder].second++;
          }

          for (int m = 0; m < k; m++) {
               int rem = kpair[m].first;
               int frequency = kpair[m].second;
               int partner = (k - rem) % k;

               if (kpair[partner].second != frequency) return false;
               if ((rem == partner) && (frequency % 2 != 0)) return false;
          }

          return true;
     }
};
```


## What changed compared to the map version

The idea is exactly the same. The only difference is how the counts are stored and looked up.

- **Map version:** `map<int, int> m` stores remainder → count. Looking up a remainder's count is `m[rem]`.
- **Pair version:** `vector<pair<int,int>> remCount` stores a list of `(remainder, count)` pairs, one for every remainder from `0` to `k-1`. Looking up a remainder's count is `remCount[rem].second`, since the remainder value is used directly as the position in the vector.

This works because remainders always fall between `0` and `k-1`, so the ==remainder value itself can be used as an index.== A pair keeps the remainder and its count/frequency bundled together at that index, which makes each entry self-describing when you loop through it.

## Step-by-step explanation

**Step 1: Set up the pairs**

```cpp
vector<pair<int,int>> remCount(k, {0, 0});
for (int i = 0; i < k; i++) {
    remCount[i].first = i;
}
```

This creates `k` pairs. The `.first` of each pair is set to its own index (0, 1, 2, ... k-1), and `.second` starts at 0. So `remCount[3]` becomes `{3, 0}` before any counting happens.

**Step 2: Count remainders**

```cpp
for (int i = 0; i < arr.size(); i++) {
    int r = ((arr[i] % k) + k) % k;   //To handle negative values
    remCount[r].second++;
}
```

For each array element, its remainder `r` is computed, and the `.second` field at position `r` is increased by one. After this loop, `remCount[r].second` holds how many array elements have remainder `r`.![[Check if array pair divisible by k 1.png]]

**Step 3: Check that every remainder has a matching partner**

```cpp
for (int i = 0; i < k; i++) {
    int r = remCount[i].first;
    int cnt = remCount[i].second;
    int partner = (k - r) % k;

    if (remCount[partner].second != cnt) return false;
    if (r == partner && cnt % 2 != 0) return false;
}
```

For each remainder `r`, its partner remainder is `(k - r) % k` (the value that, added to `r`, is divisible by `k`).

- `remCount[partner].second != cnt` checks whether the partner remainder has a different count. If they don't match, some elements would be left without a partner.
- `r == partner && cnt % 2 != 0` covers the ==self-paired cases== (remainder 0, and remainder k/2 when k is even), where a remainder pairs with itself and must therefore have an even count.

If every remainder passes both checks, the array can be split into valid pairs.![[Check if array pair divisible by k 3.png]]
![[Check if array pair divisible by k 4.png]]

# Array Pair Divisible By K — Understanding The Two Check Lines

**Tags:** #DSA #Arrays #Remainders #Pairing

## The two lines

```cpp
if (kpair[partner].second != frequency) return false;
if ((rem == partner) && (frequency % 2 != 0)) return false;
```

## What each variable means at this point

At this point in the loop, for one particular remainder value:

- `rem` = the remainder we are ==currently== looking at (a number from 0 to k-1)
- `frequency` = how many elements in the array have this remainder
- `partner` = the remainder that, when added to `rem`, gives a sum divisible by `k`

**Why a partner is needed:** if one element has remainder 2 and another has remainder 3, their sum has remainder `2 + 3 = 5`. If `k = 5`, that sum is divisible by 5. So remainder 2 and remainder 3 are "partners" — elements with these two remainders are the ones allowed to pair up with each other.

### Line 1: `if (kpair[partner].second != frequency) return false;`

This checks: **does the partner remainder have the same count as this remainder?**

`kpair[partner].second` is the frequency of the partner remainder. If it does not equal `frequency` (the count of the current remainder), that means the ==two groups are not the same size,== so some elements would be left with no one to pair with.

**Example:** k = 5, arr = [1, 2, 3, 7]

- 1 % 5 = 1
- 2 % 5 = 2
- 3 % 5 = 3
- 7 % 5 = 2

So remainder counts are: rem1 → 1 element, rem2 → 2 elements, rem3 → 1 element.

Now check remainder 2. Its partner is `5 - 2 = 3`. `kpair[3].second` is 1, but `frequency` (count of remainder 2) is 2. These don't match — `1 != 2` — so the function returns `false`. This makes sense: two elements have remainder 2, but only one element has remainder 3, so one of the remainder-2 elements has no partner. There's no valid way to pair everyone.

### Line 2: `if ((rem == partner) && (frequency % 2 != 0)) return false;`

This checks a special situation: **when a remainder is its own partner, its count must be even.**

`rem == partner` happens in exactly two cases:

- `rem = 0` (remainder 0 is always its own partner, since 0 + 0 = 0, divisible by any k)
- `rem = k/2`, but only when `k` is even (for example, if k = 6, then remainder 3 pairs with `6 - 3 = 3`, itself)

When a remainder pairs with itself, elements with that remainder can only be paired two at a time, with each other. If there are an odd number of such elements, one is always left over with no partner. That is what `frequency % 2 != 0` checks — an odd count means pairing is impossible.

**Example:** k = 6, arr = [3, 9, 15]

- 3 % 6 = 3
- 9 % 6 = 3
- 15 % 6 = 3

All three elements have remainder 3. Since `k = 6` is even, `partner` for `rem = 3` is `(6 - 3) % 6 = 3`, so `rem == partner`. `frequency = 3`, which is odd (`3 % 2 != 0`), so the function returns `false`. This makes sense: 3 has to pair with 3 (since `3 + 3 = 6`, divisible by 6), but with three such elements, one is always left without a partner.

**Contrast — same remainder, even count:** arr = [3, 9, 15, 21] Now all four elements have remainder 3. `frequency = 4`, which is even, so this check passes — the four elements can form two valid pairs: (3,9) and (15,21) [each pair sums to a multiple of 6].

## Why both checks are needed together

- Line 1 makes sure two _different_ remainder groups are the same size, so they can be fully matched with each other.
- Line 2 makes sure a remainder group that has to pair _with itself_ has an even number of elements, so nobody is left over.

Between the two, every remainder in the array is guaranteed either a same-size partner group or an even-sized self-pairing group — which together confirm the whole array can be split into valid pairs.
## Trace through Input 1 (arr = [1,2,3,4,5,10,6,7,8,9], k = 5)

Remainders: 1,2,3,4,0,0,1,2,3,4 `remCount` after counting: {0,2}, {1,2}, {2,2}, {3,2}, {4,2}

- r=0: partner=0, cnt=2, r is equal to partner and 2 is even — passes.
- r=1: partner=4, remCount[4].second=2, matches cnt=2 — passes.
- r=2: partner=3, remCount[3].second=2, matches cnt=2 — passes.
- r=3: partner=2, already matches (symmetric) — passes.
- r=4: partner=1, already matches (symmetric) — passes.

Result: `true`. Matches expected output.

## Trace through Input 2 (arr = [1,2,3,4,5,6], k = 10)

Remainders: 1,2,3,4,5,6 `remCount`: {0,0}, {1,1}, {2,1}, {3,1}, {4,1}, {5,1}, {6,1}, {7,0}, {8,0}, {9,0}

- r=5: partner = (10-5)%10 = 5, so r==partner, cnt=1, which is odd — fails here.

Result: `false`. Matches expected output.

## Suggested vault links

- `Errors > Logic > Wrong Problem Pattern Applied` — reached for binary search when the problem is actually a remainder-grouping problem, not a search over an ordered range.
- `Errors > Syntax` — the `if(count=n/2)` ==assignment-vs-comparison mistake== has now shown up twice; worth checking your existing "Assignment vs Comparison" note (if one exists) or creating one, since it's a recurring pattern.
- Possible new category: `Errors > Logic > Counting Without Verifying Grouping` — for cases where counting matches across a loop looks like it confirms a valid grouping/partition, but does not actually prove one exists (this problem's core bug).