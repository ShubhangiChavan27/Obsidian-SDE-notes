tags: [lld, solid, cpp]

LLD turns a high-level design into concrete classes, interfaces, data structures and algorithms.

|Part|Meaning|
|---|---|
|Module|Self-contained unit of functionality|
|Interface|Methods a module exposes|
|Data structure|How data is organised|
|Algorithm|Steps to compute something|

## Principles vs patterns

- **Design principle:** a general guideline, such as SRP.
- **Design pattern:** a proven solution to a recurring problem, such as Strategy.

Good design gives maintainability, adaptability and easier teamwork.

---

## SRP and OCP: area calculator

- **SRP:** one reason to change. Shapes compute their area, the calculator adds, the outputter formats.
- **OCP:** add a new shape without editing the calculator.

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>

class Shape {                         // interface
public:
    virtual double area() const = 0;
    virtual ~Shape() = default;
};

class Square : public Shape {
    double length;
public:
    Square(double l) : length(l) {}
    double area() const override { return length * length; }
};

class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}
    double area() const override { return 3.14159265 * radius * radius; }
};

using Shapes = std::vector<std::unique_ptr<Shape>>;

class Calculator {                    // promise: return a total
public:
    virtual double sum() const = 0;
    virtual ~Calculator() = default;
};

class AreaCalculator : public Calculator {
    const Shapes& shapes;
public:
    AreaCalculator(const Shapes& s) : shapes(s) {}
    double sum() const override {
        double total = 0;
        for (const auto& shape : shapes) total += shape->area();
        return total;
    }
};

class SumOutputter {                  // only formats
    const Calculator& calculator;
public:
    SumOutputter(const Calculator& c) : calculator(c) {}
    std::string toJSON() const { return "{\"sum\": " + std::to_string(calculator.sum()) + "}"; }
    std::string toHTML() const { return "<p>Sum: " + std::to_string(calculator.sum()) + "</p>"; }
};

int main() {
    Shapes shapes;
    shapes.push_back(std::make_unique<Circle>(2));
    shapes.push_back(std::make_unique<Square>(5));
    shapes.push_back(std::make_unique<Square>(6));

    AreaCalculator calculator(shapes);
    SumOutputter out(calculator);
    std::cout << out.toJSON() << "\n" << out.toHTML() << "\n";
}
```

**Logic**

1. Put different shapes in one list of `Shape` pointers.
2. `shape->area()` automatically runs the right version (polymorphism).
3. The outputter asks the calculator for the total and formats it.

`unique_ptr` owns each object and frees its memory automatically.

---

## Liskov Substitution Principle (LSP)

A child must work wherever its parent is expected, without breaking the parent's promise.

**Bad idea:** `VolumeCalculator : public AreaCalculator`. Callers expect area from an `AreaCalculator` but would get volume.

**Better:** `VolumeCalculator : public Calculator`, a sibling of `AreaCalculator`. Give it a list of 3D shapes that have `volume()`. `SumOutputter` works with both because it only expects "a total".

---

## Quick revision

> [!summary]
> 
> - SRP: separate by reason to change.
> - OCP: extend with new classes.
> - LSP: keep the parent's promise.

> [!question] Practice
> 
> 1. Add a `Triangle`. Which existing classes change?
> 2. Write `VolumeCalculator` with a `Cube`.