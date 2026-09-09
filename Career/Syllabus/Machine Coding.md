> Note: Machine coding interview round — what it is, general approach, and commonly asked problems. Pattern details live in [[Design Patterns]].

## What is a Machine Coding Round?

- A type of interview round (common at product-based companies) where you design and write working, runnable code for a small system — not just an algorithm.
- Usually given 60–90 minutes.
- Example problems: design a parking lot system, design a rate limiter, design a tic-tac-toe game, design an in-memory key-value store, design a splitwise/expense-sharing app.
- Evaluated on:
    1. Does the code actually run and produce correct output?
    2. Is the class design clean (proper use of OOP: classes, interfaces, encapsulation)?
    3. Is the code extensible (can new features be added without rewriting everything)?
    4. Is the code readable (naming, structure, no giant functions)?

Difference from DSA rounds: DSA rounds test algorithmic thinking on a well-defined problem. Machine coding rounds test object-oriented design and code structuring on an open-ended problem, often by applying patterns from [[Design Patterns]].

---

## General Approach to a Machine Coding Problem

1. **Clarify requirements** — list the exact features to build (don't assume).
2. **Identify entities/classes** — nouns in the problem often become classes (e.g., `ParkingSlot`, `Vehicle`, `Ticket`).
3. **Identify relationships** — does one class contain another? Inherit from another? Use another?
4. **Pick relevant design patterns** — see [[Design Patterns]]; don't force-fit patterns, use them only where they naturally solve a problem.
5. **Code incrementally** — get a basic version working first, then add features.
6. **Write a `main`/driver method** — to demonstrate the system actually works end to end.

---

## Commonly Asked Machine Coding Problems (mapped to patterns)

|Problem|Patterns typically used|
|---|---|
|Parking Lot System|Factory (vehicle types), Strategy (pricing)|
|Splitwise / Expense Sharing|Strategy (split methods: equal/percentage/exact)|
|Rate Limiter|Strategy (algorithm: token bucket vs sliding window), Singleton|
|Tic-Tac-Toe / Chess|State (game state), Strategy (win-check logic)|
|Elevator System|State (elevator state), Observer (requests)|
|Logging Framework|Singleton, Chain of Responsibility (log level filtering), Decorator (log formatting)|
|Notification System|Observer, Factory (notification type: SMS/email/push)|
|Food Delivery / Cab Booking|Strategy (fare calculation), Observer (order status updates), State (order lifecycle)|

_(See [[Design Patterns]] for what each pattern means and other examples.)_

---

## Tips for the Round

- Prefer composition over inheritance where possible — easier to extend later.
- Use interfaces for anything that might have multiple implementations (e.g., a `PaymentMethod` interface with `CreditCard`, `UPI` implementations).
- Don't over-engineer — apply a pattern only when the problem actually needs that flexibility.
- Keep SOLID principles in mind while designing (see [[Design Patterns]]).

---

## To Do

- Practice implementing 2–3 of the commonly asked problems above end to end.