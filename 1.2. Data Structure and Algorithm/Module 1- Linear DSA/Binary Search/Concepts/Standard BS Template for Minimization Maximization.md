
```
int low = min_possible_ans, high = max_possible_ans;
int ans = -1;

while (low <= high) {
    int mid = low + (high - low) / 2;
    if (isPossible(mid)) {
        ans = mid;             // Store valid answer
        high = mid - 1;    // Try to find a smaller valid answer (for minimization)
    } else {
        low = mid + 1;         // Search in upper half
    }
}
return ans;
```