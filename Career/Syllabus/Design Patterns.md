> Note: Reference note on core object-oriented design patterns — Creational, Structural, and Behavioral.

## What is a Design Pattern?

- A reusable, general solution to a commonly occurring problem in object-oriented software design.
- Not a finished piece of code — a template/approach that you adapt to your specific situation.
- Grouped into three categories based on what they solve: object creation, object composition, and object communication.

---

## Creational Patterns (how objects are created)

|Pattern|What it solves|Example use|
|---|---|---|
|**Singleton**|Ensure only one instance of a class exists|Logger, configuration manager, connection pool|
|**Factory**|Create objects without exposing the exact creation logic to the caller|Creating different `Vehicle` types (Car, Bike) based on input|
|**Builder**|Construct complex objects step by step, avoiding huge constructors|Building a `Pizza` object with many optional toppings|

---

## Structural Patterns (how classes/objects are composed)

|Pattern|What it solves|Example use|
|---|---|---|
|**Adapter**|Let incompatible interfaces work together|Wrapping a third-party payment API to match your own interface|
|**Decorator**|Add behavior to an object dynamically, without modifying its class|Adding toppings to a coffee order, each adding cost/description|
|**Facade**|Provide a simple interface to a complex subsystem|A single `PlaceOrderService` that internally calls inventory, payment, and shipping systems|
|**Composite**|Treat individual objects and groups of objects uniformly|File system: files and folders both respond to `getSize()`|

---

## Behavioral Patterns (how objects communicate)

|Pattern|What it solves|Example use|
|---|---|---|
|**Strategy**|Swap an algorithm at runtime without changing the class using it|Different fare calculation strategies for a cab booking system|
|**Observer**|Notify multiple objects when one object's state changes|Stock price update notifying multiple subscribers|
|**State**|Change an object's behavior when its internal state changes|Order status: Placed → Shipped → Delivered, each with different allowed actions|
|**Command**|Encapsulate a request as an object, so it can be queued/undone|Undo/redo functionality in a text editor|
|**Chain of Responsibility**|Pass a request along a chain of handlers until one handles it|Middleware/validation pipeline (e.g., request passes through auth check → rate limit check → business logic)|

---

## SOLID Principles (closely tied to design patterns)

- **S**ingle Responsibility — a class should have only one reason to change.
- **O**pen/Closed — open for extension, closed for modification.
- **L**iskov Substitution — subclasses should be usable wherever their parent class is expected.
- **I**nterface Segregation — prefer many small, specific interfaces over one large one.
- **D**ependency Inversion — depend on abstractions (interfaces), not concrete implementations.

---

## To Do

- Review SOLID principles with concrete code examples.
- Add code snippets for each pattern once implemented.