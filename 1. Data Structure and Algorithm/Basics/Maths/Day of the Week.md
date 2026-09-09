Elapsed Days Logic
## The Core Idea

The code counts **elapsed days**, not the current day. Each loop only adds days that have **fully passed**. The last, incomplete part of the date is added separately, in smaller units (month, then day).

## Example: 15 March 2024

### Step 1: The Year Loop

```cpp
for(int i = 1970; i < year; i++)
```

This runs from 1970 up to, but not including, 2024. It adds up all days in years 1970 through 2023 - years that have fully completed.

It does not add anything for 2024, because 2024 has not fully passed yet. The ==running year=='s contribution comes later, from the ==month loop and the day count==.

### Step 2: The Month Loop

```cpp
for(int m = 0; m < month - 1; m++)
```

Since month = 3 (March), this runs for m = 0 and m = 1, adding the days in January and February. These are the months of 2024 that fully completed before March started.

It does not add anything for March itself, since March is still in progress. The running month is deliberately left out of this loop.

### Step 3: The day - 1 Step

```cpp
totaldays += day - 1;
```

This adds the days that have fully passed within March: days 1 through 14.

It is day - 1, not day, because if today is the 15th, only 14 full days of March have gone by. The 15th itself is still in progress.

## Putting It Together

For 15 March 2024:

- Years 1970 to 2023 -> added by the year loop
- January + February 2024 (completed months of the running year) -> added by the month loop
- Days 1 to 14 of March (completed days of the running month) -> added by day - 1

## Answer to the Question

- The running year's contribution is captured by the month loop and the day - 1 step, not by the year loop.
- The running month's contribution is captured entirely by the day - 1 step.

Nothing is missing. Each loop intentionally stops one unit short, because the last partial unit (the current year's elapsed months, and the current month's elapsed days) is handled in a finer-grained way by the next step down.

## Full Code

```cpp
class DayOfTheWeek {
public:
      bool isLeap(int year){
            if(year%400==0 || (year%4==0 && year%100!=0)) return true;
            else return false;
      }

	string solve(int day,int month,int year) {
    		vector<int> daysInMonth={31,28,31,30,31,30,31,31,30,31,30,31};  //July,August=31

            if(isLeap(year)) daysInMonth[1]=29;

            //Now count days from 1970
            int totaldays=0;
            for(int i=1970; i<year;i++){  //consider only completed year- not running yeaar
                  if(isLeap(i)) totaldays += 366;
                  else totaldays+= 365;
            }

            // Now count complete months
            for(int m=0;m<month-1;m++){           //Since month starts from 0 here
                  totaldays +=daysInMonth[m];
            }

            //Add the days : count elapsed days, not today's day
            totaldays +=day-1;

        //Finally find the week day reference date: 1 January 1970 was a Thursday.
            vector<string> week=
        {"Thursday", "Friday","Saturday","Sunday","Monday","Tuesday","Wednesday"};
            

            return week[totaldays%7] ;
      }
};
```

## What If the Starting Year Changes?

If you change the starting year, **two things** must change together, not just one.

### 1. The year loop's starting point

cpp

```cpp
for(int i=1970; i<year; i++)
```

To start from, say, 2000 instead of 1970:

cpp

```cpp
for(int i=2000; i<year; i++)
```

This part is straightforward - just change the loop's starting value.

### 2. The reference weekday

This is the part that is easy to forget. The formula `totaldays % 7` only works because we know exactly which weekday the starting date (1 January 1970) falls on - Thursday. That fact is what makes the `week` array line up correctly.

If the starting year changes to 2000, we must also find out what weekday **1 January 2000** was, and reorder the `week` array to start from that day instead.

Example: 1 January 2000 was a Saturday. So the array would need to become:

cpp

```cpp
vector<string> week =
{"Saturday", "Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday"};
```

### Why Both Must Change Together

The whole technique rests on one anchor: a (==reference date, reference weekday) pair==. The loop counts how many days have passed since the reference date. The array tells you what weekday that many days past the reference date lands on.

If the reference date is moved without updating the reference weekday, `totaldays % 7` will still be numerically correct, but it will point to the wrong entry in the array, and every answer will be shifted off by some number of days.

**Summary:** ==any starting year can be used,== as long as the weekday of January 1st of that year is correctly identified, and the ==`week` array is set== to start from that day.

## Reference Point

1 January 1970 was a Thursday. This is why the week array starts with Thursday:

cpp

```cpp
vector<string> week = {"Thursday", "Friday", "Saturday", "Sunday", "Monday", "Tuesday", "Wednesday"};
```

`totaldays % 7` gives the offset from Thursday, which lands on the correct weekday.