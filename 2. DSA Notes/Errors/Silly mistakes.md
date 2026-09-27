

| Category      | Mistake                                                | Action                                                                           | Input <br>                                                               |
| ------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Type mismatch | calling `.size()` on an `int`                          | int n=input.size()                                                               | vector<int> solve(int input)  Here input is integer and not a vector<br> |
| Type mismatch | returning `-1` from a `vector<int>` function           |                                                                                  |                                                                          |
| Vector        | Accessing or assigning elements without initialization | vector<vector<int>> reshapeMat(r, vector<int>(c));      // Resize reshape Matrix | vector<vector< int >> reshapeMat()                                       |
