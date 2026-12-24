
Group by the **trick that solves the problem**, not by the problem name. Your folders 01 to 03 already do this. The six loose notes just need homes.

## Suggested structure

```
00 - Index (Pattern Cheat Sheet)
01 - Core Algorithms (Foundations)
02 - Merge-Sort Counting / Order-Statistics
03 - Partitioning and Quickselect
04 - Sort Then Scan (Sorting as Preprocessing)
05 - Comparisons & Interview Theory
```

## Where each loose note goes

|Note|Folder|Pattern|
|---|---|---|
|Sort Array By Parity|03 - Partitioning|2-way partition (two keys)|
|Sort Colors|03 - Partitioning|3-way partition (Dutch flag)|
|K Closest Points to Origin|03 - Partitioning|Quickselect on a custom key|
|Minimum Absolute Difference|04 - Sort Then Scan|Sort, check neighbours|
|Minimum Bottles Visible|04 - Sort Then Scan|Sort, longest run of equals|
|Max Chunks To Make Sorted|04 - Sort Then Scan|Sorted copy, compare prefixes|

Order inside 03, from easiest to hardest: Sort Array By Parity, Sort Colors, Kth Largest, Quickselect (2 pointer vs ...), K Closest Points. That reads as a ladder: 2 groups, then 3 groups, then k-th element.

## Why these groupings

- **03 Partitioning**: the problem asks for a group split or the k-th element, so you don't need a full sort. One partition pass or quickselect is the answer.
- **04 Sort Then Scan**: sorting is only step 1. After sorting, the answer sits in neighbours, runs, or prefixes, so a single linear scan finishes it.
- **02 Merge-Sort Counting**: the answer is a count of pairs, which you get by counting during the merge step.

## Small cleanups

- Rename or delete the **Untitled** note in folder 02.
- Move "04 - Comparisons & Interview Theory" to 05, so the problem-solving folders come before the theory folder.
- Add a tag to each note, for example `#pattern/partition`, `#pattern/sort-then-scan`, `#pattern/merge-count`. Then one search shows every problem of a pattern, even across folders.

## The Index note (00)

Make one revision page with a "when you see this, do that" table, linking to each note:

| If the problem says...                    | Think                             | Note                               |
| ----------------------------------------- | --------------------------------- | ---------------------------------- |
| Move/group by a condition                 | Partition                         | [[3. Sort Array By Parity]]        |
| Only 3 distinct values                    | Dutch flag                        | [[2. Sort Colors]]                 |
| k smallest / k-th element                 | Quickselect or heap               | [[4. K Closest Points to Origin]]  |
| Closest / minimum gap pair                | Sort, scan neighbours             | [[1. Minimum Absolute Difference]] |
| Minimum groups / chains with equal values | Sort, max frequency               | [[2. Minimum Bottles Visible]]     |
| Split so each part is independent         | Prefix max or sorted-copy compare | [[3. Max Chunks To Make Sorted]]   |
| Count pairs (i < j with a condition)      | Merge sort counting               | [[1. Inversion Count]]             |

The table is the part you'll reread before an interview. Each row trains you to spot the pattern from the wording, and the notes hold the details.