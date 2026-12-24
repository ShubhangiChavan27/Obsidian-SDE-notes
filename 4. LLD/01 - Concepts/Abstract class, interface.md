C++ has no `interface` keyword, so an interface is _written_ as an abstract base class and _implemented_ through inheritance. But not every abstract base class is an interface.

- **Interface:** ==🟡only pure virtual functions== (plus a virtual destructor), with no data. It says ==🟡_what_ a class can do.==
- **Abstract base class:** has at least one pure virtual function, but can also hold data and implemented functions. It can say ==🟡_what_, and also share some of the _how_.==

```cpp
#include <iostream>
#include <string>
#include <utility>

// Interface: contract only
struct Shape {
    virtual double area() const = 0;
    virtual ~Shape() = default;
};

// Abstract base class: contract + shared code
class NamedShape : public Shape {
    std::string name_;
public:
    explicit NamedShape(std::string name) : name_(std::move(name)) {}
    void print() const {                       // reused by all subclasses
        std::cout << name_ << ": " << area() << '\n';
    }
};

class Square : public NamedShape {
    double s_;
public:
    explicit Square(double s) : NamedShape("Square"), s_(s) {}
    double area() const override { return s_ * s_; }
};

// Works with any Shape, including ones written later
double total(const Shape& a, const Shape& b) { return a.area() + b.area(); }
```

**What is abstract here?**

1. `Shape` is abstract because `area() = 0` is a pure virtual function.
2. `NamedShape` inherits `area()` but doesn't implement it. Therefore, `NamedShape` is also abstract.
3. `print()` is a concrete method. It provides reusable functionality to subclasses.
4. A child class must implement `area()` to become concrete.

```c++
double total(const Shape& a, const Shape& b) {
    return a.area() + b.area();
}
```
Example of **runtime polymorphism (dynamic dispatch)** using virtual functions.

Notice:
- `Shape&` means it accepts a reference to any object derived from `Shape`.
- `area()` is a virtual function in `Shape`.
- C++ decides which implementation to call based on the actual object type at runtime.

**What concept is being demonstrated?**

==🟡**Polymorphism + abstraction + code reuse.**==

- `Shape` provides the common interface.
- `NamedShape` provides reusable functionality.
- `Square` and `Circle` provide their own implementations.
- `total()` works with any derived shape without knowing its concrete type.
    

> [!NOTE]
> 
> **Interview takeaway:** This is runtime polymorphism. A base-class reference can refer to different derived-class objects, and virtual functions ensure that the correct overridden implementation is called.

The two give you different kinds of reuse:

- **Implementation inheritance** lets derived classes reuse the base's code, such as `print()`.
- **Interface inheritance** lets _callers_ be reused, such as `total()`, which works with any `Shape`.

A class can also inherit from several interfaces (`class File : public Readable, public Writable`). This is usually safe, whereas multiple inheritance of stateful classes can cause ambiguity and the "diamond problem".

If your main goal is just to reuse code, prefer **composition** (hold an object as a member and call it). Use public inheritance when the derived class truly _is a_ kind of the base.

For polymorphism resolved at compile time, you can also use templates, with C++20 **concepts** describing the required interface without any inheritance.