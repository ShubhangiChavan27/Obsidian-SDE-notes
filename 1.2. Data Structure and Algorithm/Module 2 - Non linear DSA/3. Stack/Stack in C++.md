## What is a stack?

A stack is a **linear data structure** whose operations follow **LIFO** (Last In, First Out), also described as FILO (First In, Last Out). The most recently added element is removed first.

## Core operations

| Operation  | What it does                                |
| ---------- | ------------------------------------------- |
| Push       | Adds an element to the top                  |
| Pop        | Removes the top element                     |
| Peek (Top) | Returns the top element without removing it |
| IsEmpty    | Checks whether the stack is empty           |
| IsFull     | Checks whether a bounded stack is full      |

## Real-world examples

- **Undo in text editors:** the last action performed is undone first.
- **Browser history:** going back returns you to the most recently visited page.
- **Plate dispenser:** plates are added and removed at the top.

## Applications

- **Function call management:** return addresses and local variables are stored on the call stack.
- **Expression evaluation and syntax parsing:** converting infix expressions to postfix or prefix, and evaluating them.

## 1. Concept

A **stack** is a data structure that follows the **LIFO** rule: _Last In, First Out_. The last item you put in is the first item you take out.

Think of a pile of plates. You add a plate on the top, and you remove a plate from the top. You cannot take a plate from the middle.

```
        push(30)  -->  | 30 |  <-- top
                       | 20 |
                       | 10 |
                       ------
        pop()     -->  removes 30 first
```

### Main operations

|Operation|Meaning|Time|
|---|---|---|
|`push(x)`|Add `x` on the top|O(1)|
|`pop()`|Remove the top item (returns nothing)|O(1)|
|`top()`|Read the top item|O(1)|
|`empty()`|Is the stack empty?|O(1)|
|`size()`|Number of items|O(1)|

### Where a stack is used

- Function calls (the call stack)
- Undo and redo
- Checking balanced brackets
- Expression evaluation (postfix, infix)
- Depth First Search (DFS) without recursion
- Next greater element and monotonic stack problems

---
## 2. Syntax: `std::stack` (STL)

Header file: `<stack>`

```cpp
#include <iostream>
#include <stack>
using namespace std;

int main() {
    // Declaration: stack<DataType> name;
    stack<int> numberStack;

    // push: add elements on top
    numberStack.push(10);
    numberStack.push(20);
    numberStack.push(30);

    // top: read the top element (does NOT remove it)
    cout << "Top: " << numberStack.top() << endl;      // 30

    // size: how many elements
    cout << "Size: " << numberStack.size() << endl;    // 3

    // pop: remove the top element (returns void)
    numberStack.pop();
    cout << "Top after pop: " << numberStack.top() << endl;  // 20

    // empty: check before top() or pop()
    while (!numberStack.empty()) {
        cout << numberStack.top() << " ";
        numberStack.pop();
    }
    // Output: 20 10

    return 0;
}
```

### Dry run

Start: `numberStack = []` (top is on the right)

|Step|Code|Stack after|Output|
|---|---|---|---|
|1|`push(10)`|[10]||
|2|`push(20)`|[10, 20]||
|3|`push(30)`|[10, 20, 30]||
|4|`top()`|[10, 20, 30]|`Top: 30`|
|5|`size()`|[10, 20, 30]|`Size: 3`|
|6|`pop()`|[10, 20]||
|7|`top()`|[10, 20]|`Top after pop: 20`|
|8|loop: print 20, pop|[10]|`20`|
|9|loop: print 10, pop|[]|`10`|
|10|`empty()` is true, loop ends|[]||

---
## 3. Important rules and common mistakes

- `pop()` returns **void**. It does not give you the value. Read with `top()` first, then call `pop()`.
- Calling `top()` or `pop()` on an **empty** stack is **undefined behavior**. Always check `empty()` first.
- You **cannot loop** over a stack with an index or an iterator. You can only see the top item.
- To copy all items, pop them one by one into another container.
- `stack` is a **container adapter**. By default it uses `deque` inside. You can choose another container:

```cpp
stack<int, vector<int>> vectorBackedStack;   // uses vector inside
stack<int, list<int>>   listBackedStack;     // uses list inside
```

---
## 4. Build your own stack (array based)

This helps you understand how a stack works inside. It is also asked in interviews.

### Logic

- Keep an array `data` and an integer `topIndex`.
- `topIndex = -1` means the stack is empty.
- `push`: first increase `topIndex`, then store the value.
- `pop`: only decrease `topIndex`. The old value stays in memory but is ignored.
- `peek`: return `data[topIndex]`.

```cpp
#include <iostream>
using namespace std;

class MyStack {
private:
    int* data;        // array that stores the elements
    int topIndex;     // index of the top element, -1 if empty
    int capacity;     // maximum number of elements

public:
    // Constructor: create the array and mark the stack as empty
    MyStack(int maxSize) {
        capacity = maxSize;
        data = new int[capacity];
        topIndex = -1;
    }

    // Destructor: free the memory
    ~MyStack() {
        delete[] data;
    }

    bool isEmpty() const {
        return topIndex == -1;
    }

    bool isFull() const {
        return topIndex == capacity - 1;
    }

    // Add a value on the top
    void push(int value) {
        if (isFull()) {
            cout << "Stack overflow" << endl;
            return;
        }
        topIndex++;               // move to the next free position
        data[topIndex] = value;   // store the value
    }

    // Remove the top value
    void pop() {
        if (isEmpty()) {
            cout << "Stack underflow" << endl;
            return;
        }
        topIndex--;               // the old value is now ignored
    }

    // Read the top value
    int peek() const {
        if (isEmpty()) {
            cout << "Stack is empty" << endl;
            return -1;
        }
        return data[topIndex];
    }
};

int main() {
    MyStack stack(3);

    stack.push(5);
    stack.push(8);
    stack.push(12);
    stack.push(99);                      // overflow, capacity is 3
    cout << stack.peek() << endl;        // 12
    stack.pop();
    cout << stack.peek() << endl;        // 8
    return 0;
}
```

### Dry run

`capacity = 3`, so `data = [_, _, _]`, `topIndex = -1`

|Step|Call|topIndex|data (used part)|Output|
|---|---|---|---|---|
|1|`push(5)`|0|[5]||
|2|`push(8)`|1|[5, 8]||
|3|`push(12)`|2|[5, 8, 12]||
|4|`push(99)`: `isFull()` is true (2 == 3-1)|2|[5, 8, 12]|`Stack overflow`|
|5|`peek()`|2|[5, 8, 12]|`12`|
|6|`pop()`|1|[5, 8]||
|7|`peek()`|1|[5, 8]|`8`|

---
## 5. Classic problem: Balanced Brackets

**Problem:** Given a string with `()`, `{}`, `[]`, check if the brackets are balanced.

### Logic

1. Go through the string from left to right.
2. If the character is an **opening** bracket, push it on the stack.
3. If it is a **closing** bracket:
    - If the stack is empty, the string is not balanced.
    - Look at the top. It must be the matching opening bracket. If not, the string is not balanced. If yes, pop it.
4. At the end, the stack must be empty. Any leftover opening bracket means not balanced.

**Complexity:** Time O(n), Space O(n).

```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

bool isBalanced(const string& expression) {
    stack<char> openBrackets;   // holds opening brackets waiting for a match

    for (char currentChar : expression) {
        // Case 1: opening bracket, remember it
        if (currentChar == '(' || currentChar == '{' || currentChar == '[') {
            openBrackets.push(currentChar);
        }
        // Case 2: closing bracket, it must match the latest opening bracket
        else if (currentChar == ')' || currentChar == '}' || currentChar == ']') {
            if (openBrackets.empty()) {
                return false;   // nothing to match with
            }

            char lastOpen = openBrackets.top();
            bool isMatch = (currentChar == ')' && lastOpen == '(') ||
                           (currentChar == '}' && lastOpen == '{') ||
                           (currentChar == ']' && lastOpen == '[');

            if (!isMatch) {
                return false;   // wrong type of bracket
            }
            openBrackets.pop(); // matched, remove it
        }
    }

    // Balanced only if no opening bracket is left
    return openBrackets.empty();
}

int main() {
    cout << boolalpha;
    cout << isBalanced("{[()]}") << endl;   // true
    cout << isBalanced("{[(])}") << endl;   // false
    return 0;
}
```

### Dry run with `"{[(])}"`

|Step|`currentChar`|Action|Stack (top on right)|
|---|---|---|---|
|1|`{`|opening, push|[ { ]|
|2|`[`|opening, push|[ {, [ ]|
|3|`(`|opening, push|[ {, [, ( ]|
|4|`]`|closing, top is `(`, no match|return **false**|

Result: `false`

### Dry run with `"{[()]}"`

|Step|`currentChar`|Action|Stack (top on right)|
|---|---|---|---|
|1|`{`|push|[ { ]|
|2|`[`|push|[ {, [ ]|
|3|`(`|push|[ {, [, ( ]|
|4|`)`|top is `(`, match, pop|[ {, [ ]|
|5|`]`|top is `[`, match, pop|[ { ]|
|6|`}`|top is `{`, match, pop|[ ]|
|End||stack is empty|return **true**|

---
## 6. Use cases of stack with examples

| Use case                      | Why a stack fits                                  |
| ----------------------------- | ------------------------------------------------- |
| Reverse a string              | Items come out in the opposite order they went in |
| Undo in an editor             | The latest change must be undone first            |
| Function calls (call stack)   | The last function called must finish first        |
| Postfix expression evaluation | Operands wait until their operator arrives        |
| Next greater element          | Keeps only the useful candidates on top           |
| Depth First Search (DFS)      | Go deep first, come back to the latest branch     |

### 6.1 Reverse a string

**Logic:** Push every character. Then pop them all. Because of LIFO, the last character comes out first.

```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

string reverseWithStack(const string& text) {
    stack<char> letters;

    // Push every character in the original order
    for (char currentChar : text) {
        letters.push(currentChar);
    }

    // Pop every character: they come out in reverse order
    string reversedText = "";
    while (!letters.empty()) {
        reversedText += letters.top();
        letters.pop();
    }
    return reversedText;
}

int main() {
    cout << reverseWithStack("abc") << endl;   // cba
    return 0;
}
```

**Dry run with `"abc"`**

|Step|Action|Stack (top on right)|`reversedText`|
|---|---|---|---|
|1|push `a`|[a]|""|
|2|push `b`|[a, b]|""|
|3|push `c`|[a, b, c]|""|
|4|top is `c`, pop|[a, b]|"c"|
|5|top is `b`, pop|[a]|"cb"|
|6|top is `a`, pop|[]|"cba"|

Result: `cba`

### 6.2 Undo feature in a text editor

**Logic:** Before every change, save the old text on an `undoHistory` stack. When the user presses undo, take the top text from the stack and make it the current text.

```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

class SimpleEditor {
private:
    string currentText;           // the text the user sees now
    stack<string> undoHistory;    // older versions of the text

public:
    // Add new text, but first save the current version
    void type(const string& newText) {
        undoHistory.push(currentText);
        currentText += newText;
    }

    // Go back to the previous version
    void undo() {
        if (undoHistory.empty()) {
            cout << "Nothing to undo" << endl;
            return;
        }
        currentText = undoHistory.top();   // restore the old version
        undoHistory.pop();
    }

    void show() const {
        cout << "Text: \"" << currentText << "\"" << endl;
    }
};

int main() {
    SimpleEditor editor;
    editor.type("Hello");
    editor.type(" World");
    editor.show();    // Text: "Hello World"
    editor.undo();
    editor.show();    // Text: "Hello"
    editor.undo();
    editor.show();    // Text: ""
    editor.undo();    // Nothing to undo
    return 0;
}
```

**Dry run**

|Step|Call|`undoHistory` (top on right)|`currentText`|Output|
|---|---|---|---|---|
|1|`type("Hello")`|[""]|"Hello"||
|2|`type(" World")`|["", "Hello"]|"Hello World"||
|3|`show()`|["", "Hello"]|"Hello World"|`Text: "Hello World"`|
|4|`undo()`|[""]|"Hello"||
|5|`show()`|[""]|"Hello"|`Text: "Hello"`|
|6|`undo()`|[]|""||
|7|`show()`|[]|""|`Text: ""`|
|8|`undo()`, stack is empty|[]|""|`Nothing to undo`|

### 6.3 Function calls (the call stack)

**Concept:** When a function calls another function, the computer keeps the unfinished function on a stack. The newest call finishes first, then control goes back to the older call. This is why too-deep recursion causes a **stack overflow**.

```cpp
#include <iostream>
using namespace std;

// Factorial using recursion: n! = n * (n-1)!
int factorial(int number) {
    if (number == 1) {
        return 1;                            // base case
    }
    return number * factorial(number - 1);   // wait for the smaller call
}

int main() {
    cout << factorial(3) << endl;   // 6
    return 0;
}
```

**Dry run of `factorial(3)`**

Going down (calls are pushed):

|Step|Action|Call stack (top on right)|
|---|---|---|
|1|`main` calls `factorial(3)`|[main, f(3)]|
|2|`f(3)` calls `factorial(2)`|[main, f(3), f(2)]|
|3|`f(2)` calls `factorial(1)`|[main, f(3), f(2), f(1)]|

Coming back (calls are popped):

|Step|Action|Call stack|
|---|---|---|
|4|`f(1)` returns 1|[main, f(3), f(2)]|
|5|`f(2)` returns 2 * 1 = 2|[main, f(3)]|
|6|`f(3)` returns 3 * 2 = 6|[main]|

Result: `6`

### 6.4 Evaluate a postfix expression

**Concept:** In postfix form the operator comes after the operands. Example: `2 + 3 * 4` becomes `234*+`. No brackets are needed.

**Logic:**

1. If the character is a digit, push it.
2. If it is an operator, pop two values. The first pop is the **right** operand, the second pop is the **left** operand.
3. Calculate `left operator right` and push the result.
4. At the end, the one value left on the stack is the answer.

```cpp
#include <iostream>
#include <stack>
#include <string>
#include <cctype>
using namespace std;

// Works for single-digit numbers, for example "234*+"
int evaluatePostfix(const string& expression) {
    stack<int> values;

    for (char currentChar : expression) {
        if (isdigit(currentChar)) {
            values.push(currentChar - '0');   // convert char to number
        } else {
            int rightOperand = values.top(); values.pop();
            int leftOperand  = values.top(); values.pop();
            int result = 0;

            switch (currentChar) {
                case '+': result = leftOperand + rightOperand; break;
                case '-': result = leftOperand - rightOperand; break;
                case '*': result = leftOperand * rightOperand; break;
                case '/': result = leftOperand / rightOperand; break;
            }
            values.push(result);   // result waits for the next operator
        }
    }
    return values.top();
}

int main() {
    cout << evaluatePostfix("234*+") << endl;   // 14
    return 0;
}
```

**Dry run with `"234*+"`**

|Step|`currentChar`|Action|Stack (top on right)|
|---|---|---|---|
|1|`2`|push 2|[2]|
|2|`3`|push 3|[2, 3]|
|3|`4`|push 4|[2, 3, 4]|
|4|`*`|right = 4, left = 3, push 3 * 4 = 12|[2, 12]|
|5|`+`|right = 12, left = 2, push 2 + 12 = 14|[14]|
|End||return top|**14**|

### 6.5 Next greater element (monotonic stack)

**Problem:** For each number in an array, find the first number to its right that is bigger. If there is none, use `-1`.

Example: `[4, 5, 2, 10]` gives `[5, 10, 10, -1]`.

**Logic:**

1. Go from **right to left**.
2. The stack holds candidate numbers that are to the right of the current number.
3. Pop all numbers that are smaller than or equal to the current number. They can never be the answer for this number or for numbers further left.
4. If the stack is empty, the answer is `-1`. Otherwise the answer is the top.
5. Push the current number.

**Complexity:** Time O(n), because each number is pushed once and popped at most once. Space O(n).

```cpp
#include <iostream>
#include <stack>
#include <vector>
using namespace std;

vector<int> nextGreaterElements(const vector<int>& numbers) {
    int totalCount = numbers.size();
    vector<int> answers(totalCount, -1);   // default answer is -1
    stack<int> candidates;                 // values to the right of current index

    for (int index = totalCount - 1; index >= 0; index--) {
        int currentValue = numbers[index];

        // Remove values that are not greater than the current value
        while (!candidates.empty() && candidates.top() <= currentValue) {
            candidates.pop();
        }

        // If something is left, it is the next greater element
        if (!candidates.empty()) {
            answers[index] = candidates.top();
        }

        candidates.push(currentValue);
    }
    return answers;
}

int main() {
    vector<int> numbers = {4, 5, 2, 10};
    vector<int> answers = nextGreaterElements(numbers);
    for (int value : answers) {
        cout << value << " ";   // 5 10 10 -1
    }
    cout << endl;
    return 0;
}
```

**Dry run with `[4, 5, 2, 10]`**

|Step|`index`|`currentValue`|Pop while top <= current|`answers[index]`|Stack after push (top on right)|
|---|---|---|---|---|---|
|1|3|10|stack empty, nothing to pop|-1|[10]|
|2|2|2|top 10 > 2, no pop|10|[10, 2]|
|3|1|5|pop 2 (2 <= 5); top 10 > 5 stops|10|[10, 5]|
|4|0|4|top 5 > 4, no pop|5|[10, 5, 4]|

Result: `[5, 10, 10, -1]`

### 6.6 Depth First Search (DFS) without recursion

**Logic:** Use your own stack instead of the call stack.

1. Push the start node.
2. Pop a node. If it is already visited, skip it.
3. Mark it visited and print it.
4. Push all its unvisited neighbors.
5. Repeat until the stack is empty.

Graph used in the example (adjacency list):

```
0 -> 1, 2
1 -> 3
2 -> 3
3 -> (none)
```

```cpp
#include <iostream>
#include <stack>
#include <vector>
using namespace std;

void dfsIterative(const vector<vector<int>>& graph, int startNode) {
    vector<bool> visited(graph.size(), false);
    stack<int> nodesToVisit;

    nodesToVisit.push(startNode);

    while (!nodesToVisit.empty()) {
        int currentNode = nodesToVisit.top();
        nodesToVisit.pop();

        if (visited[currentNode]) {
            continue;                 // already processed, skip
        }

        visited[currentNode] = true;
        cout << currentNode << " ";

        // Push neighbors so they are explored next
        for (int neighbor : graph[currentNode]) {
            if (!visited[neighbor]) {
                nodesToVisit.push(neighbor);
            }
        }
    }
    cout << endl;
}

int main() {
    vector<vector<int>> graph = {
        {1, 2},   // neighbors of node 0
        {3},      // neighbors of node 1
        {3},      // neighbors of node 2
        {}        // neighbors of node 3
    };
    dfsIterative(graph, 0);   // 0 2 3 1
    return 0;
}
```

**Dry run from node 0**

|Step|Pop|Visited?|Output so far|Push|Stack after (top on right)|
|---|---|---|---|---|---|
|0||||start node 0|[0]|
|1|0|no, mark visited|`0`|1, 2|[1, 2]|
|2|2|no, mark visited|`0 2`|3|[1, 3]|
|3|3|no, mark visited|`0 2 3`|none|[1]|
|4|1|no, mark visited|`0 2 3 1`|none (3 is visited)|[]|

Stack is empty, so the search ends. Output: `0 2 3 1`

> [!note] Why 2 comes before 1 Node 2 was pushed last, so it is on the top and is popped first. If you want the order `0 1 3 2`, push the neighbors in reverse order.

---
## 7. Quick revision

- LIFO: last in, first out.
- Include `<stack>`, declare with `stack<Type> name;`
- `push`, `pop`, `top`, `empty`, `size`: all O(1).
- `pop()` returns nothing. Use `top()` first.
- Always check `empty()` before `top()` or `pop()`.
- No iteration over a stack.
- Common uses: brackets, undo, DFS, expression evaluation, monotonic stack.

## 8. Practice problems

- [ ] Valid Parentheses
- [ ] Min Stack
- [ ] Evaluate Reverse Polish Notation
- [ ] Next Greater Element
- [ ] Daily Temperatures
- [ ] Largest Rectangle in Histogram
- [ ] Implement Queue using Stacks