----
## Problem  [[Simulation loop]]

Given `n` teams in a tournament:

- If team count is even: `n/2` matches played, `n/2` teams advance.
- If team count is odd: one team advances automatically, `(n-1)/2` matches played, `(n-1)/2 + 1` teams advance.

Return total matches played until one winner remains.

**Example:** n = 7 → 3 + 2 + 1 = 6 matches.
**Input 1:** n = 7  
**Output 1:** 6  
**Explanation 1:** Details of the tournament: 
- 1st Round: Teams = 7, Matches = 3, and 4 teams advance. 
- 2nd Round: Teams = 4, Matches = 2, and 2 teams advance. 
- 3rd Round: Teams = 2, Matches = 1, and 1 team is declared the winner. Total number of matches = 3 + 2 + 1 = 6.
## Simulation Solution

```cpp
class CountOfMatches {
public:
    int solve(int n) {
        int team = n;
        int totalMatches = 0;

        while (team != 1) {
            int matches = 0;
            int teamAdvance = 0;
            if (team % 2 == 0) {
                matches = team / 2;
                teamAdvance = team / 2;
            } else {
                matches = (team - 1) / 2;
                teamAdvance = (team - 1) / 2 + 1;
            }
            totalMatches += matches;
            team = teamAdvance;
        }

        return totalMatches;
    }
};
```

## Bug Pattern: Using the Original Input Instead of the Loop State Variable

This is the core mistake made across multiple attempts on this problem.

**What happened:** A variable `==team==` was introduced to represent the ==_current_ number of teams remaining,== meant to change every round. But inside the loop body, the calculations kept referencing `n` (the original input) instead of `team`.

**Why it's dangerous:** `n` never changes, so:

- The match/advance calculations are frozen at round 1's numbers forever.
- Even after correctly adding `team = teamAdvance` at the end of the loop, `team` gets reassigned based on stale values computed from `n`, causing the state to bounce between a small set of numbers (e.g. 7 → 4 → 3 → 4 → 3 → ...) and ==never reach the loop's exit condition==.
- Result: infinite loop, or wrong totals if it happens to terminate.

**The fix:** Once inside a loop meant to evolve some state, _every_ read of "the current value" must come from the state variable (`team`), never from the original parameter (`n`). `n` should only be used once — to initialize `team` before the loop starts.

==**General rule to remember:**==

> ==Anything representing "the current state" must be read from the variable being updated each iteration, never from the original input, once inside the loop. The input variable is only for initialization.==

### Checklist when writing simulation loops

- [ ] Is there a state variable that's supposed to change each iteration?
- [ ] Does every formula inside the loop reference that state variable, not the original input?
- [ ] Is the state variable actually reassigned at the end of each iteration?
- [ ] Trace through 2–3 iterations by hand before trusting the loop terminates.

## Better Solution: O(1) Math

Since exactly one team is eliminated per match, and the tournament always ends with exactly 1 team remaining out of `n`, the total number of matches is simply:

```cpp
int solve(int n) {
    return n - 1;
}
```

No loop needed — every match eliminates exactly one team, so `n - 1` matches must be played to go from `n` teams to 1 winner.

## Related Notes

- Errors > Logic > Count Check Inside Loop [[Four Divisors]]