## Problem

Convert a column number to its Excel column title.   
(Similar to [[Reverse Integer (watch infinite loop condition)]])

Input: columnNumber = 1 → Output: "A" 
Input: columnNumber = 28 → Output: "AB"

## My Original (Wrong) Code

```cpp
class ConvertToTitle {
public:
	string solve(int n) {
        string columnTitle;
        columnTitle = to_string((n-1)/26) + ((n-1)%26);
        return columnTitle;
    }
};
```

### Error 1: Treated this as a normal base-26 number

Excel column numbering is base-26, but it has no zero digit. The letters go from 1 (A) to 26 (Z), then wrap to AA. My formula only computed one division and one remainder, but the answer can need many letters, so this needs a loop.

**Fix:** Before taking the remainder each time, subtract 1 from n. This shifts the digit range from 1–26 down to 0–25, which lines up with 'A'–'Z'.

### Error 2: Added an integer to a string, expecting a letter

```cpp
columnTitle = to_string((n-1)/26) + ((n-1)%26);
```

`(n-1)%26` is an integer. Adding an integer to a string does not convert it into a letter.

**Fix:** Convert the digit to a character using `'A' + digit`, and make sure the result is a `char`, not an `int`.

## Corrected Code

```cpp
class ConvertToTitle {
public:
	string solve(int n) {

            string columnTitle;

    		while(n>0){
                  n--;
                  int rem= n%26;   //same as lastdigitdigit=num%10;
                  columnTitle = char('A'+rem) + columnTitle; // Put columnTitle later, otherwise BA would be answer
                  n/=26;           //same as n= n/10;
            }

            return columnTitle;
      }
};
```

## Trace: n = 28

|Step|n (after --)|rem|letter|columnTitle|n (after /26)|
|---|---|---|---|---|---|
|1|27|1|B|"B"|1|
|2|0|0|A|"AB"|0|

Loop stops when n = 0. Final result: "AB"

## Key Takeaway

Whenever a numbering system starts at ==1 instead of 0== (like Excel columns), subtract 1 before doing modulo/division. This is different from normal base conversion, which starts at 0.

Also: the new letter must go **before** the existing columnTitle, not after — since digits are computed from least significant to most significant, appending at the end would reverse the letters (e.g. "BA" instead of "AB").