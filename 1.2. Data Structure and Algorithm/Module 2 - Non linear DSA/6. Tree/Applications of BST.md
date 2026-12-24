
🧠 Core idea:
BST = Maintain ORDERED data + efficient search/update.

### 1. Dynamic sorted data

Data keeps changing but must remain ordered.
→ insert / delete / search
→ prices, orders, live data

Now you can ask:
> How many Amazon orders have price less than ₹600?
> What is the next price greater than ₹600?
> What is the smallest price?
> What is the largest price?
This is why BSTs are useful for **dynamic sorted data**
### 🧠 Remember:
> **BST = Sorted data that changes.**

### 2. Ordering queries

→ min / max
→ floor / ceil
→ predecessor / successor
→ smallest greater / largest smaller

### 3. Range queries
Because data is ordered:
→ values between X and Y
→ smaller / greater elements
→ count/order-statistics (with augmented BST)

### 4. Sorting
Insert elements → Inorder traversal
→ sorted output

### 5. Double-ended priority queue
Balanced BST:
→ leftmost = min
→ rightmost = max
→ extractMin + extractMax in O(log n)
### 🧠 Memory hook
**"BST has two ends: left = MIN, right = MAX."**

### 6. Standard libraries
C++:
→ set / map
→ typically Red-Black Tree
→ ordered operations O(log n)

Java:
→ TreeSet / TreeMap
→ typically Red-Black Tree

### 7. Databases
BST concept → B-Tree / B+ Tree
→ database indexing

### Complexity
Ordinary BST:
Search/Insert/Delete = O(h)
Worst case h = n → O(n)

Balanced BST:
h = O(log n)
→ Search/Insert/Delete = O(log n)

Inorder traversal = O(n)
→ gives sorted order

"Whenever I need data to stay SORTED while I SEARCH, INSERT, DELETE, or ask BEFORE/AFTER/RANGE questions, think BST."