**General rule to remember:**==  [[Count Of Matches - Tournament Simulation]]

> Anything representing "the current state" must be read from the variable being updated each iteration, never from the original input, once inside the loop. The input variable is only for initialization.


A single wrong symbol, like `i++` instead of `i--`, can turn a correct-looking loop into one that runs completely ==out of bounds and crashes the program==. Always double check that a counting loop is actually moving in the direction you intend.  [[8. Reverse a string]]