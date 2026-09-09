## General Lesson

When counting a "streak" or "run" inside a loop:

- Use one variable for the ==_current_== streak, and one variable for the ==_best_== streak ==so far.==
- Reset the current streak to 0 the moment the streak-breaking condition happens.
- Update the best streak using the current streak's value, not by blindly adding 1.

Refer
[[Max Consecutive Ones]]