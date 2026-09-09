For `arr = [1, 2, 1]`, each level of the tree decides one element: level 1 decides `arr[0]=1`, level 2 decides `arr[1]=2`, level 3 decides `arr[2]=1`. At every box, going left means "include this element in the sum," going right means "exclude it."

Following all 8 paths from root to leaf gives the sums: `4, 3, 2, 1, 3, 2, 1, 0` — which is exactly the output `[0, 1, 1, 2, 2, 3, 3, 4]`, just in a different order (the teal boxes are the 8 leaves, one for each possible subset).

Notice the value `1` and `2` each appear twice among the leaves — that happens because the array has a repeated value (`1` at both index 0 and index 2), so two different subsets can land on the same total.
![[subset_sums_recursion_tree.png]]