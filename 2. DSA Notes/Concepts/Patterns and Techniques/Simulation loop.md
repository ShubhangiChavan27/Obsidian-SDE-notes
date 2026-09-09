Checklist when writing simulation loops

- [ ] Is there a state variable that's supposed to change each iteration?
- [ ] Does every formula inside the loop reference that state variable, not the original input?
- [ ] Is the state variable actually reassigned at the end of each iteration?
- [ ] Trace through 2–3 iterations by hand before trusting the loop terminates.

A **simulation loop** is a loop that step-by-step mimics a ==real process happening over time== or rounds, updating some state each time, instead of computing the answer directly with a formula.

In your tournament problem:

- The "process" is rounds of the tournament.
- The "state" is the number of teams remaining (`team`).
- Each loop iteration represents **one round**: it looks at the current state, decides what happens (even/odd teams), then updates the state for the next round.

So the loop is literally simulating the tournament, round by round, the same way it would actually play out — as opposed to jumping straight to the answer with `n - 1`.

**General pattern of a simulation loop:**

```
state = initial_value
while (state hasn't reached the end condition):
    do something based on current state
    update state for the next step
```

This kind of loop is common when:

- A process has rounds/steps that change some quantity over time (like teams shrinking, water filling a tank, a game board evolving).
- There's no easy direct formula, or you're not sure of one yet, so you model each step explicitly.

The bug you kept hitting is specific to simulation loops: since the ==loop's whole purpose is to track how the state changes==, forgetting to read from the state variable (and accidentally reading the original input instead) breaks the entire simulation, because the loop no longer reflects reality — it just repeats the same first step forever.