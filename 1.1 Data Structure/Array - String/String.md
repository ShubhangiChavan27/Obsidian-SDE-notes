### What is a String?

A string is a ==sequence of characters== used to represent textual data. These characters can include letters, numbers, symbols, and even special characters like whitespace or punctuation. Strings are one of the most commonly used data types in programming and are fundamental to handling input, output, and data processing tasks.

In most programming languages, a string is treated as a data structure that stores characters in a ==linear, indexed format==, meaning each character can be accessed individually using an index. For example, in the string "hello", the character 'h' is at index 0, 'e' at index 1, and so on.

Strings are typically enclosed in ==quotation marks==:

- Single quotes 'Hello' or  

- Double quotes "Hello"

Depending on the language, strings may be:

- Immutable (unchangeable after creation) – e.g., Python, Java  
      
- Mutable (modifiable after creation) – e.g., using StringBuilder in Java or lists in Python
- 
#### Key Characteristics of Strings:

- Human-readable: Ideal for displaying and collecting user data (names, messages, etc.)  
      
- Unicode Support: Modern languages support Unicode, allowing strings to include emojis, characters from other languages (like Chinese, Arabic, etc.).  
      
- Memory Efficient (interning): Languages like Java use string interning to avoid storing duplicate string objects.
### String Interning (Java Concept)

String interning ensures that identical strings share the same memory address, improving performance in memory-constrained environments and enabling fast equality checks using ==

| String a = "hello";  <br>String b = "hello";  <br>System.out.println(a == b); // true due to interning |
| ------------------------------------------------------------------------------------------------------ |

#### Real-World Examples of Strings:

- A user's name: "Alice Johnson"  
      
- An email address: "alice@example.com"  
      
- A website URL: "https://www.example.com"  
      
- A sentence or paragraph: "System design is an important concept in software engineering."

### Common String Operations and Techniques

| Operation            | Description                           | Efficient Method                                 |
| -------------------- | ------------------------------------- | ------------------------------------------------ |
| Concatenation        | Joining strings together              | Use ''.join() in Python or StringBuilder in Java |
| Reversal             | Reverse string content                | Use two-pointer or slicing                       |
| Pattern Matching     | Find substring                        | KMP, Rabin-Karp for fast matching                |
| Substring Extraction | Get part of the string                | s[start:end] in Python                           |
| Unicode Handling     | Support for emojis, global characters | Use UTF-8 encoding/decoding                      |
