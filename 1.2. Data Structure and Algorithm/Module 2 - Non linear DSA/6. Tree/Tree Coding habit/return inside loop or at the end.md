# Return inside the loop or at the end?

**Simple rule:** Ask yourself, "When this condition is true, can anything later give a better or different answer?"

- **No** → return **inside** the loop. The answer is final.
- **Yes** → save the value in a variable, keep looping, and return **at the end**.

## Return inside the loop

Use this when the answer is **final** as soon as you find it. This is called an early exit.

- Key found in a BST search → return `true`
- Exact match in floor or ceil → return the value, because nothing can be closer than the key itself
- Checking a rule (for example, "is this a valid BST?") → return `false` at the first mistake, because one mistake is enough

```cpp
if (root->data == key) return true;     // final answer, stop now
```

## Return at the end

Use this in two cases.

**Case 1: The answer is the default, after the loop finishes without a special event.**

- Search: the loop ended with null, so the key was not found → `return false;`
- Validation: no mistake was found → `return true;`

**Case 2: You keep a best answer so far, and it may still improve.**

- Ceil and floor candidates: a closer value may exist deeper in the tree, so you only save the candidate and keep going.
- Minimum, maximum, count, sum: you need the whole walk before the answer is known.
- Insert: you must return the original root after the work is done.

```cpp
ceilValue = root->data;     // only a candidate, a better one may come
root = root->left;
...
return ceilValue;           // after the loop
```

## Quick table

|Problem|Return inside the loop|Return at the end|
|---|---|---|
|BST search|key found → `true`|not found → `false`|
|Ceil / floor|exact match → value|best candidate, or -1|
|Validate BST|rule broken → `false`|no problem found → `true`|
|Min / max / count / sum|not used|final result|
|Insert|not used|`return root`|

## Why your earlier code failed

In your ceil and floor code, the exact-match case only **assigned** the value. It did not return, so the loop could not stop. For an exact match, the answer is final, so it must be returned **inside** the loop.

## Common pattern

Most of these functions look like this:

```cpp
int result = defaultValue;            // for example -1 or false

while (condition) {
    if (finalCase) return answer;     // early exit, nothing can beat this
    // otherwise: save a candidate or move to the next node
}

return result;                        // default, or the best candidate saved
```

[[3. Floor and Ceil of BST]]