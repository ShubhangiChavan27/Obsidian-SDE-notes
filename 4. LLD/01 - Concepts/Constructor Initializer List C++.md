[[Abstract class, interface]]
## 1. Constructor Initializer List

### Definition : 

A constructor initializer list initializes class data members **before the constructor body executes**.

Syntax
```
ClassName(parameters) : member1(value1), member2(value2) {
    // Constructor body
}
```
Example
```
class NamedShape {
    std::string name_;

public:
    explicit NamedShape(std::string name)
        : name_(std::move(name)) {}
};
```
### How it works

1. `NamedShape` is the constructor (same name as class).
2. `std::string name` receives the argument.
3. `name_(std::move(name))` initializes the data member directly.
4. Constructor body executes.
## 2. What is `explicit`?

`explicit` prevents the compiler from using a single-argument constructor for **implicit type conversions**.

==🟡Without explicit==
```
class NamedShape {
public:
    NamedShape(std::string name) {}
};

NamedShape s = std::string("Square"); // Allowed
NamedShape s = "Square";              // Allowed
NamedShape s = NamedShape("Square");  // equal to this
```
The compiler implicitly converts the string into a `NamedShape` object.


==🟡With explicit==
```
class NamedShape {
public:
    explicit NamedShape(std::string name) {}
};

NamedShape s = std::string("Square"); // Error
NamedShape s(std::string("Square"));  // Allowed
NamedShape s("Square");               // Allowed
NamedShape s = NamedShape("Square);   // Allowed
```
Now, the programmer must explicitly construct the object.

|Without `explicit`|With `explicit`|
|---|---|
|Implicit conversion allowed|Implicit conversion prevented|
|`NamedShape s = "Square"`|`NamedShape s("Square")`|

> [!NOTE]
> **Simple takeaway:** `explicit` forces the programmer to make the intention of object construction clear.

## 3. Why use an initializer list?

- Initializes members directly instead of assigning values after default construction.
- Can improve efficiency.
- Required for `const` members and reference members.
- Required when a base class or member has no default constructor.

## 4. Initializer List vs Assignment

**Initializer list:**
```
NamedShape(std::string name) : name_(std::move(name)) {}
```
**Assignment inside constructor:**
```
NamedShape(std::string name) {
    name_ = name;
}
```
The second approach first default-constructs `name_` and then assigns a value.

## 5. Important Interview Points

- Initializer lists execute before the constructor body.
- Base classes are initialized before derived-class members.
- Members are initialized in the order they are declared in the class, NOT the order written in the initializer list.
- `std::move()` enables move semantics; it does not itself move data.
- `explicit` prevents unintended implicit conversions.
- `explicit` is particularly useful for single-argument constructors.
## Memorisation

| Keyword / Syntax     | Remember                    |
| -------------------- | --------------------------- |
| Initializer list `:` | Initialize members directly |
| `std::move()`        | Enable move semantics       |
| `explicit`           | Prevent implicit conversion |
| `{}`                 | Constructor body            |
`std::move()` doesn't move data itself; it enables the compiler to select move operations instead of copy operations when available.

|Term|Meaning|
|---|---|
|Lvalue|Named object with identifiable location|
|Rvalue|Temporary value|
|`&`|Lvalue reference|
|`&&`|Rvalue reference|
|`std::move()`|Casts an expression to an rvalue reference|