`ones = (ones ^ currentNumber) & (~twos);`
`twos = (twos ^ currentNumber) & !ones;`        [[Single Number II-3 times]]
### Why?

`!` and `~` are completely different operators in C++:

|Operator|Meaning|Example|
|---|---|---|
|`!`|Logical NOT|`!5` → `0`|
|`~`|Bitwise NOT|`~010` → `...101`|

Here we're manipulating **individual bits**, so we need **bitwise NOT `~