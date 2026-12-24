
1. Brute Force approach : Nested loop 
2. Prefix-Suffix method
3. Optimal : Two pointer approach

Optimal : Two pointer approach

```C++
class TrappingRainwater {
public:
     int trap(vector<int> &input)
     {
     int n=input.size();
     int left=0,right=n-1,leftMax=0,rightMax=0,waterlevel=0;
     while(left<right)
     {
          leftMax=max(leftMax,input[left]);
          rightMax=max(rightMax,input[right]);
          if(leftMax<=rightMax)  //smaller height decide the level
          {
          // waterlevel += min(leftMax,rightMax)-input[left];
          //using side with smaller maximum for calculation
          waterlevel += leftMax-input[left];
          left++;
          }
          else
          {
          // waterlevel += min(leftMax,rightMax)-input[right];
          waterlevel += rightMax-input[right];
          right--;
          }
     }
     return waterlevel;
     }
};
```



| i   | left | right | height[left] | height[right] | Which pointer moves? | leftMax | rightMax | water added | total |
| --- | ---- | ----- | ------------ | ------------- | -------------------- | ------- | -------- | ----------- | ----- |
| 1   | 0    | 11    | 0            | 1             | left                 | 0       | 0        | 0           | 0     |
| 2   | 1    | 11    | 1            | 1             | left                 | 1       | 1        | 0           | 0     |
| 3   | 2    | 11    | 0            | 1             | left                 | 1       | 1        | 1           | 1     |
| 4   | 3    | 11    | 2            | 1             | right                | 2       | 1        | 0           | 1     |
| 5   | 3    | 10    | 2            | 2             | left                 | 2       | 2        | 0           | 1     |
| 6   | 4    | 10    | 1            | 2             | left                 | 2       | 2        | 1           | 2     |
| 7   | 5    | 10    | 0            | 2             | left                 | 2       | 2        | 2           | 4     |
| 8   | 6    | 10    | 1            | 2             | left                 | 2       | 2        | 1           | 5     |
| 9   | 7    | 10    | 3            | 2             | right                | 3       | 2        | 0           | 5     |
| 10  | 7    | 9     | 3            | 1             | right                | 3       | 2        | 1           | 6     |
| 11  | 7    | 8     | 3            | 2             | right                | 3       | 2        | 0           | 6     |
| 12  | 7    | 7     | 3            | 3             | right                | 3       | 3        | 0           | 6     |



