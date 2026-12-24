## Common Idea

- The **outer loop** controls the rows.
- The **inner loop(s)** control what is printed in each row: spaces, stars, numbers or letters.
- For each pattern, ask two questions: how many items are printed in row `i`, and what is the value of each item?

## Driver Code

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    // ... all 22 functions go here (given below) ...
};

int main() {
    int patternNumber, n;
    cout << "Enter pattern number (1 to 22): ";
    cin >> patternNumber;
    cout << "Enter n: ";
    cin >> n;

    Solution obj;
    switch (patternNumber) {
        case 1:  obj.pattern1(n);  break;
        case 2:  obj.pattern2(n);  break;
        case 3:  obj.pattern3(n);  break;
        case 4:  obj.pattern4(n);  break;
        case 5:  obj.pattern5(n);  break;
        case 6:  obj.pattern6(n);  break;
        case 7:  obj.pattern7(n);  break;
        case 8:  obj.pattern8(n);  break;
        case 9:  obj.pattern9(n);  break;
        case 10: obj.pattern10(n); break;
        case 11: obj.pattern11(n); break;
        case 12: obj.pattern12(n); break;
        case 13: obj.pattern13(n); break;
        case 14: obj.pattern14(n); break;
        case 15: obj.pattern15(n); break;
        case 16: obj.pattern16(n); break;
        case 17: obj.pattern17(n); break;
        case 18: obj.pattern18(n); break;
        case 19: obj.pattern19(n); break;
        case 20: obj.pattern20(n); break;
        case 21: obj.pattern21(n); break;
        case 22: obj.pattern22(n); break;
        default: cout << "Invalid pattern number" << endl;
    }
    return 0;
}
```

## All 22 Functions

```cpp
class Solution {
public:
    // 1. Square of stars
    // Output (n=3): ***  ***  ***
    void pattern1(int n) {
        for (int row = 0; row < n; row++) {
            for (int col = 0; col < n; col++) cout << "*";
            cout << endl;
        }
    }

    // 2. Right-angled triangle of stars
    // Row i has i stars.  Dry run (n=3): 1, 2, 3 stars
    void pattern2(int n) {
        for (int row = 1; row <= n; row++) {
            for (int col = 1; col <= row; col++) cout << "*";
            cout << endl;
        }
    }

    // 3. Number triangle: 1 / 12 / 123
    // Row i prints the numbers 1 to i.
    void pattern3(int n) {
        for (int row = 1; row <= n; row++) {
            for (int num = 1; num <= row; num++) cout << num;
            cout << endl;
        }
    }

    // 4. Number triangle: 1 / 22 / 333
    // Row i prints the number i, i times.
    void pattern4(int n) {
        for (int row = 1; row <= n; row++) {
            for (int col = 1; col <= row; col++) cout << row;
            cout << endl;
        }
    }

    // 5. Inverted triangle of stars
    // Row 1 has n stars, the last row has 1 star.
    void pattern5(int n) {
        for (int row = n; row >= 1; row--) {
            for (int col = 1; col <= row; col++) cout << "*";
            cout << endl;
        }
    }

    // 6. Inverted number triangle: 12345 / 1234 / ... / 1
    void pattern6(int n) {
        for (int row = n; row >= 1; row--) {
            for (int num = 1; num <= row; num++) cout << num;
            cout << endl;
        }
    }

    // 7. Star pyramid
    // Row i (from 0): (n-i-1) spaces, (2i+1) stars, (n-i-1) spaces.
    void pattern7(int n) {
        for (int row = 0; row < n; row++) {
            for (int s = 0; s < n - row - 1; s++) cout << " ";
            for (int star = 0; star < 2 * row + 1; star++) cout << "*";
            for (int s = 0; s < n - row - 1; s++) cout << " ";
            cout << endl;
        }
    }

    // 8. Inverted star pyramid
    // Row i (from 0): i spaces, (2(n-i)-1) stars, i spaces.
    void pattern8(int n) {
        for (int row = 0; row < n; row++) {
            for (int s = 0; s < row; s++) cout << " ";
            for (int star = 0; star < 2 * (n - row) - 1; star++) cout << "*";
            for (int s = 0; s < row; s++) cout << " ";
            cout << endl;
        }
    }

    // 9. Diamond = pyramid on top + inverted pyramid below
    void pattern9(int n) {
        pattern7(n);
        pattern8(n);
    }

    // 10. Half diamond: stars grow to n, then shrink back to 1
    // Total rows = 2n - 1.
    void pattern10(int n) {
        for (int row = 1; row <= 2 * n - 1; row++) {
            int stars = (row <= n) ? row : 2 * n - row;
            for (int col = 0; col < stars; col++) cout << "*";
            cout << endl;
        }
    }

    // 11. Binary triangle: 1 / 01 / 101 / 0101
    // The first digit of a row is 1 for even rows (from 0), else 0.
    // Each next digit is the opposite of the previous one.
    void pattern11(int n) {
        for (int row = 0; row < n; row++) {
            int digit = (row % 2 == 0) ? 1 : 0;
            for (int col = 0; col <= row; col++) {
                cout << digit;
                digit = 1 - digit;   // flip 0 <-> 1
            }
            cout << endl;
        }
    }

    // 12. Number crown: 1 ... 1 / 12 ... 21 / 123 ... 321
    // Left numbers go up, then spaces, then right numbers go down.
    void pattern12(int n) {
        for (int row = 1; row <= n; row++) {
            for (int num = 1; num <= row; num++) cout << num;
            for (int s = 0; s < 2 * (n - row); s++) cout << " ";
            for (int num = row; num >= 1; num--) cout << num;
            cout << endl;
        }
    }

    // 13. Increasing number triangle: 1 / 2 3 / 4 5 6
    // One counter keeps increasing across all rows.
    void pattern13(int n) {
        int counter = 1;
        for (int row = 1; row <= n; row++) {
            for (int col = 1; col <= row; col++) {
                cout << counter << " ";
                counter++;
            }
            cout << endl;
        }
    }

    // 14. Increasing letter triangle: A / AB / ABC
    void pattern14(int n) {
        for (int row = 0; row < n; row++) {
            for (char ch = 'A'; ch <= 'A' + row; ch++) cout << ch;
            cout << endl;
        }
    }

    // 15. Reverse letter triangle: ABCDE / ABCD / ... / A
    void pattern15(int n) {
        for (int row = n; row >= 1; row--) {
            for (char ch = 'A'; ch < 'A' + row; ch++) cout << ch;
            cout << endl;
        }
    }

    // 16. Letter ramp: A / BB / CCC
    // Row i prints the i-th letter, (i+1) times.
    void pattern16(int n) {
        for (int row = 0; row < n; row++) {
            char letter = 'A' + row;
            for (int col = 0; col <= row; col++) cout << letter;
            cout << endl;
        }
    }

    // 17. Letter hill: A / ABA / ABCBA
    // Letters go up to the middle, then go down.
    void pattern17(int n) {
        for (int row = 0; row < n; row++) {
            for (int s = 0; s < n - row - 1; s++) cout << " ";

            char ch = 'A';
            int middle = (2 * row + 1) / 2;
            for (int col = 1; col <= 2 * row + 1; col++) {
                cout << ch;
                if (col <= middle) ch++;   // going up
                else ch--;                 // going down
            }

            for (int s = 0; s < n - row - 1; s++) cout << " ";
            cout << endl;
        }
    }

    // 18. Letter triangle (end-fixed): E / DE / CDE / BCDE / ABCDE
    // Each row starts one letter earlier and always ends at the n-th letter.
    void pattern18(int n) {
        for (int row = 0; row < n; row++) {
            for (char ch = 'A' + n - 1 - row; ch <= 'A' + n - 1; ch++) cout << ch;
            cout << endl;
        }
    }

    // 19. Symmetric void
    // Top half: stars shrink, gap grows. Bottom half: the reverse.
    void pattern19(int n) {
        for (int row = 0; row < n; row++) {
            for (int s = 0; s < n - row; s++) cout << "*";
            for (int s = 0; s < 2 * row; s++) cout << " ";
            for (int s = 0; s < n - row; s++) cout << "*";
            cout << endl;
        }
        for (int row = 0; row < n; row++) {
            for (int s = 0; s < row + 1; s++) cout << "*";
            for (int s = 0; s < 2 * (n - row - 1); s++) cout << " ";
            for (int s = 0; s < row + 1; s++) cout << "*";
            cout << endl;
        }
    }

    // 20. Symmetric butterfly
    // Stars on both sides grow to n, then shrink. Total rows = 2n - 1.
    void pattern20(int n) {
        for (int row = 1; row <= 2 * n - 1; row++) {
            int stars = (row <= n) ? row : 2 * n - row;
            int spaces = 2 * (n - stars);
            for (int s = 0; s < stars; s++) cout << "*";
            for (int s = 0; s < spaces; s++) cout << " ";
            for (int s = 0; s < stars; s++) cout << "*";
            cout << endl;
        }
    }

    // 21. Hollow rectangle (n x n)
    // Print a star only on the border, otherwise a space.
    void pattern21(int n) {
        for (int row = 0; row < n; row++) {
            for (int col = 0; col < n; col++) {
                if (row == 0 || row == n - 1 || col == 0 || col == n - 1)
                    cout << "*";
                else
                    cout << " ";
            }
            cout << endl;
        }
    }

    // 22. Number pattern (concentric squares), size (2n-1) x (2n-1)
    // Value = n - (distance from the nearest border).
    void pattern22(int n) {
        int size = 2 * n - 1;
        for (int row = 0; row < size; row++) {
            for (int col = 0; col < size; col++) {
                int top = row;
                int left = col;
                int bottom = size - 1 - row;
                int right = size - 1 - col;
                int distance = min(min(top, bottom), min(left, right));
                cout << n - distance;
            }
            cout << endl;
        }
    }
};
```

## Dry Run (Pattern 7, n = 3)

|row|spaces (n-row-1)|stars (2*row+1)|Line printed|
|---|---|---|---|
|0|2|1|`*`|
|1|1|3|`***`|
|2|0|5|`*****`|

Result:

```
  *  
 *** 
*****
```

## Dry Run (Pattern 22, n = 3)

The size is 2 × 3 − 1 = 5. Check the cell at row 1, col 2:

- top = 1, left = 2, bottom = 3, right = 2
- the smallest of these is 1, so the value is 3 − 1 = **2**

Final output:

```
33333
32223
32123
32223
33333
```

## Key Points to Remember

- Pyramids need spaces before and after the stars. Count the spaces carefully.
- Patterns 9, 10 and 20 use `2n - 1` rows.
- Many judges compare output exactly. Check the sample output for spaces between characters, and add `" "` after each item if the problem shows them.
- Pattern 22 prints numbers without spaces, so it only looks right for `n` up to 9.

---

Which pattern do you want first for a full step-by-step dry run?