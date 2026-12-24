### **5. Remember this for interviews**

|Syntax|Meaning|
|---|---|
|`vector<int> arr`|Pass by value (copy)|
|`vector<int>& arr`|Pass by reference (original)|
|`const vector<int>& arr`|Read-only reference (no copy)|

For DSA problems where you don't need to modify the input vector, prefer:

```
const vector<int>& arr
```

provided the platform accepts that signature.