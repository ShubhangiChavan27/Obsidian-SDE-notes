
**What are Arrays?**

An array is a data structure that stores a fixed-size ==sequence of elements== of the ==same type== in ==contiguous memory locations==. Arrays are fundamental to most programming languages and are crucial for solving a wide range of problems efficiently.

#### Key Properties of Arrays:

- Indexed Access: Each element is accessed via its index. Indexing starts at 0.  
    
- Constant Time Retrieval: Access time is O(1) because you can directly calculate the memory address.  
      
- Fixed Size (Static Arrays): Once defined, you cannot resize the array in languages like C and Java.    
    
- Resizable (Dynamic Arrays): Languages like Python and C++ provide dynamic versions with automatic resizing.
    
#### Real-World Use Cases:

- Buffering: Storing incoming data temporarily.    
    
- Implementing Heaps: Binary heaps are usually array-based.  
      
- Cache Systems: Frequently accessed data stored for fast retrieval.  
      
- Lookup Tables: When indexing by integer, arrays are faster than hash maps.

Declaring Arrays in Different Languages:

|   |   |   |
|---|---|---|
|Language|Static Declaration|Dynamic Declaration|
|C|int arr[5];|int *arr = malloc(n * sizeof(int));|
|Python|arr = [1, 2, 3, 4, 5]|Automatically managed as dynamic lists|
|Java|int[] arr = new int[5];|Use ArrayList<Integer> for dynamic resizing|
|C++|int arr[5];|Use std::vector<int> arr; for dynamic size|

**Common Operations on Arrays**

| Operation                        | Time Complexity | Description                       |
| -------------------------------- | --------------- | --------------------------------- |
| Traversal                        | O(n)            | Visit every element once          |
| Insertion (end)                  | O(1) amortized  | In dynamic arrays                 |
| Insertion (middle/start)         | O(n)            | Requires shifting                 |
| Deletion                         | O(n)            | Due to element shifting           |
| Searching (Linear)               | O(n)            | Check each element                |
| Searching (Binary, sorted array) | O(log n)        | Only for sorted arrays            |
| Sorting (Merge/Quick Sort)       | O(n log n)      | Efficient general-purpose sorting |
