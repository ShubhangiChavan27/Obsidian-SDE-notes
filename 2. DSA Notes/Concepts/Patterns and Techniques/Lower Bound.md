| Function         | Meaning                |
| ---------------- | ---------------------- |
| `lower_bound(x)` | First element **>= x** |
| `upper_bound(x)` | First element **> x**  |
| Target = 5       | Meaning                |
| Lower Bound      | first value `>= 5`     |
| Upper Bound      | first value `> 5`      |
LOWER → >=
UPPER → >

Lower Bound → first value >= target
Upper Bound → first value >  target

So:

- **Lower Bound:** greater than **OR equal to**
- **Upper Bound:** strictly greater than

Array = [2, 3, 5, 5, 7, 10]
Target = 5

LB: 
2  3  [5]  5  7  10
       ↑
    >= 5

UB:
2  3  5  5  [7]  10
             ↑
            > 5