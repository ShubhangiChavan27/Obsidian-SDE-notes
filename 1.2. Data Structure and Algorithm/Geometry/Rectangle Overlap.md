## Problem

An axis-aligned rectangle is given as `[x1, y1, x2, y2]`, where `(x1, y1)` is the bottom-left corner and `(x2, y2)` is the top-right corner. Two rectangles overlap only if the area of their intersection is positive — touching at an edge or a corner does not count as overlap.

Given two rectangles `rec1` and `rec2`, return `true` if they overlap, otherwise `false`.

**Examples**

- `rec1 = [0,0,2,2]`, `rec2 = [1,1,3,3]` → `true`
- `rec1 = [0,0,1,1]`, `rec2 = [1,0,2,1]` → `false`

## Correct Solution

```cpp
class Rectangle {
public:
    bool check(vector<int> input1, vector<int> input2) {
    
    // (Bottom of Rec1<Top of Rec2) AND (Top of Rec1> Bottom of Rec2)
       bool overlapX= input1[0]<input2[2] && input1[2]>input2[0];
    // (Left of Rec1< Right of Rec2) AND (Right of Rec1>Left of Rec2)
       bool overlapY= input1[1]<input2[3] && input1[3]>input2[0];

        return overlapX && overlapY;
    }
};
```

### Why it works

Two rectangles overlap only if their projections onto the X-axis overlap **and** their projections onto the Y-axis overlap.

- `overlapX`: input1's left edge is ==before== input2's right ==edge==, and input2's left edge is before input1's right edge.
- `overlapY`: same idea using the y-coordinates.

==Strict `<`== (not `<=`) makes ==touching edges count as no overlap,== matching the problem statement.

### Equivalent "no-overlap" version

This is the same logic seen from the opposite direction — check the four ways two rectangles definitely do not overlap, then negate:

```cpp
class Rectangle {
public:
    bool check(vector<int> input1, vector<int> input2) {
        bool noOverlap = (input1[2] <= input2[0]) ||  // input1 entirely left of input2
                          (input2[2] <= input1[0]) ||  // input2 entirely left of input1
                          (input1[3] <= input2[1]) ||  // input1 entirely below input2
                          (input2[3] <= input1[1]);    // input2 entirely below input1

        return !noOverlap;
    }
};
```

Both versions are mathematically identical (De Morgan's law: NOT(A or B or C or D) equals NOT A AND NOT B AND NOT C AND NOT D).

## Logic errors encountered while solving

### Attempt 1 — comparing width and height instead of position

```cpp
if((input1[i+2]-input1[i]==input2[i+2]-input2[i]) &&
   (input1[i+3]-input1[i+1]==input2[i+3]-input2[i]))
```

This checked whether the two rectangles had the same width and height — a completely different question from whether they overlap. It happened to pass the two sample cases by coincidence. It also had an `else return false` inside the loop that made the loop exit after the first iteration, plus a missing return path.

Lesson: passing the given examples is not proof of correctness. Always test against a case not in the examples (for instance, one rectangle fully inside another) before trusting a solution.

### Attempt 2 — checking only one corner's relative position

```cpp
if((input2[2] > input1[0]) && (input2[3]>input1[1]) 
   && input2[0]> input1[0] && input2[1]>input1[1])
```

This only handled the case where rec2's bottom-left corner sits up and to the right of rec1's. It broke on cases like:

- `rec1=[0,0,4,4]`, `rec2=[-1,-1,1,1]` (rec2 overlapping rec1's bottom-left corner from outside)
- `rec1=[2,2,4,4]`, `rec2=[0,0,3,3]` (rec2 below-left of rec1 but still overlapping)

Lesson: overlap must be checked symmetrically — both rectangles' edges against each other, on both axes — not by assuming one particular spatial arrangement.

## Key takeaway

The rectangle array always has exactly 4 elements (x1, y1, x2, y2) by the problem's definition, so ==direct indexing is simpler and safer than looping.== The clean way to think about the problem: check axis-by-axis overlap (X and Y independently), then require both to be true. This automatically covers every spatial arrangement without needing to reason about corners or directions separately.

![][https://youtu.be/wx0nyomRS_U]