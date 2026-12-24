#DSA #LearningMethod

# How logic gets built when I'm stuck — the question sequence

Reference this whenever starting a new problem and the approach isn't obvious yet. This is the _pattern_ of questions that worked for the [[3. Zero One Matrix - Brute Force]] BFS problem — reusable on other problems too.

## 1. Test the wrong idea against a concrete example first

Before being told an approach is wrong, trace it through a small matrix by hand.

- Row-only scan → tested on `[[1,1,1],[1,1,1],[0,1,1]]` → found it misses zeros in other rows.
- Spiral traversal → same matrix → found spiral order has nothing to do with zero positions.

**Takeaway:** don't just accept "that's wrong" — build one small example and walk the idea through it. The example itself reveals _why_ it fails, not just _that_ it fails.

## 2. Find a real-world analogy for the correct idea before coding

"Ripples in a pond" — zeros are where the ripple starts, each ring outward is one more step. This gave a mental model before any C++ was written.

**Takeaway:** if a data structure or algorithm feels abstract, look for a physical analogy first. Code follows naturally once the picture is clear.

## 3. Separate "brute force" from "optimized" — build brute force first

Even though brute force isn't the final answer, writing it first:

- Confirms the logic is understood in its simplest form (check every cell against every zero).
- Makes the _next_ version's improvement obvious (BFS reuses already-computed distances instead of rescanning everything).

**Takeaway:** when the optimized approach feels too abstract, ask "what's the simplest version of this that would still work?" and build that first.

## 4. Break the solution into small, named pieces — one at a time

Instead of writing the whole function at once, each piece was isolated:

- Piece 1: loop over every cell
- Piece 2: handle the zero case + declare output
- Piece 3: handle the non-zero case (brute-force distance)
- Piece 4: scan for nearest zero

For BFS specifically:

- Visited tracking → queue → seeding loop → BFS while-loop → neighbor check → distance update

**Takeaway:** don't try to write 15 lines correctly in one go. Write 2 lines, get them right, then write the next 2.

## 5. Before writing a piece, answer it in plain English first

Examples of questions asked before code:

- "What value should `smallestDistance` start at, and why not 0?"
- "If `(r,c)`'s distance is known, and `(nr,nc)` is one step farther, what's `(nr,nc)`'s distance?"

**Takeaway:** if the plain-English sentence can't be written, the code can't be written correctly either — the sentence _is_ the logic; code is just translating it.

## 6. When code is submitted, check syntax AND logic separately

Two different categories of feedback, kept distinct:

- **Syntax errors** (e.g. `.first()` vs `.first`, `push{}` vs `push()`, missing `()` on `size`) — mechanical, fixed by rule.
- **Logic errors** (e.g. distance formula computing neighbor-to-current instead of current-carries-the-real-distance) — fixed by re-deriving from the plain-English rule in step 5.

**Takeaway:** when code doesn't work, ask separately — "is this a typo/syntax issue, or did I misunderstand what the line should even compute?" They need different fixes.

## 7. When output is wrong, trace the actual run, don't guess

For the final BFS bug (while-loop nested inside the seeding loop), the fix came from:

- Running the buggy code against a real example.
- Comparing actual vs. expected output number by number.
- Asking "what would have to be true, given these numbers, about the _order_ things ran in?"

**Takeaway:** wrong output + a wrong guess at the cause wastes time. Trace what the code _actually did_, step by step, against a small example — the mismatch between "what should happen" and "what did happen" points straight at the bug.

## 8. Fix one thing, re-test, repeat

Bugs were fixed one at a time, then re-run — not five things changed at once. This kept each fix verifiable on its own.

**Takeaway:** if several things look wrong at once, fix the one most likely to be the _root cause_ first, re-test, and see what's left before touching anything else.