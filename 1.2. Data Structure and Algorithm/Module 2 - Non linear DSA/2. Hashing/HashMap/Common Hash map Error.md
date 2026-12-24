> [!warning] Careful with `operator[]` In C++, `map[key]` on a missing key **inserts** the key with value 0. That would make a new number look like a duplicate. Use `find()` to read values without inserting.

``` c++
 else if(firstIndex[currentPrefixSum]) {
                longest = i-firstIndex[currentPrefixSum];
            }
```

```c++
 else if (firstIndexOfSum.find(prefixSum) != firstIndexOfSum.end()) {
            // Same prefix sum seen before, so the elements in between sum to 0
            int length = i - firstIndexOfSum[prefixSum];
            longestLength = max(longestLength, length);
        }
```

