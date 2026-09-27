## What is System Design?

System Design is the process of planning and structuring the components of a system so that it fulfills all functional and non-functional requirements. It defines:

- How each part of the system works
- How parts interact with each other
- How data flows between them

### Key questions it answers

1. How will the system handle a large number of users?
2. What happens if one part of the system fails?
3. How will different services communicate with each other?

> System design is not only about writing code. It is about thinking like an architect so the system is robust, scalable, and maintainable over time.

### Analogy: Designing a City

|City Element|System Design Equivalent|
|---|---|
|Roads|Data flow|
|Buildings|Components|
|Utilities|Services|
|City plan|Architecture|

---
## Why is System Design Important?

### 1. Scalability

The system should handle more users without slowing down or crashing.

- **Vertical scaling** — using bigger machines
- **Horizontal scaling** — using more machines

**Example:** Facebook and YouTube serve millions of users at once because of a well-designed, distributed architecture.

### 2. Fault Tolerance and High Availability

The system should keep working even if a part of it fails. This is achieved through **redundancy** and **backup strategies**.

**Example:** In an e-commerce system, if the payment gateway fails, the product catalog should still work.

### 3. Performance Optimization

Good design uses the right databases, caching strategies, and reduces network delays for fast response times.

**Example:** Netflix uses caching so movie previews load instantly instead of querying the server every time.

### 4. Security

Includes secure data storage, authentication, and access control.

**Example:** Passwords must be encrypted and stored using hashing algorithms.

### 5. Maintainability and Extensibility

A modular, well-structured design lets developers add features or fix bugs without breaking other parts of the system.

---

## Types of System Design

### 1. High-Level Design (HLD)

HLD is the architectural blueprint of a system — a macro-level (big-picture) overview.

> Analogy: HLD is like the city planning stage before individual buildings are constructed. It shows how major zones (residential, commercial, roads, water supply) connect.

**Purpose:**

- Helps architects and senior engineers visualize the structure before development
- Decides technology choices (database, language, frameworks, APIs)
- Breaks the system into major subsystems/modules

**What HLD includes:**

- System architecture diagram (services/modules)
- Data flow between components (e.g., frontend → backend → database)
- Interfaces/APIs connecting modules
- Tech stack overview
- Security and performance strategy at a high level

**Example — Ride-hailing app (like Uber), HLD components:**

- User Service (login/signup)
- Driver Service (location tracking, ride status)
- Ride Matching Service
- Payment Service
- Notification Service
- Maps Integration API

Each is shown as a separate box, with arrows showing communication method (e.g., REST API, message queue).

### 2. Low-Level Design (LLD)

LLD is the detailed internal plan for how each individual component works — at the class or module level.

> Analogy: If HLD is city planning, LLD is the blueprint for each building — room layouts, plumbing, electrical lines, materials.

**Purpose:**

- Gives developers exact implementation details for each component
- Defines class diagrams, object relationships, database schemas, business logic
- Lets development teams start coding with clarity and consistency

**What LLD includes:**

- Class diagrams with attributes and methods
- Function-level logic (inputs, outputs, validations)
- Database schema design with relationships (ERD)
- Error handling and edge cases
- Detailed API specifications (request/response formats)

**Example — "User Service" in a ride-hailing app, LLD details:**

- `User` class with fields: `user_id`, `name`, `email`, `phone`, `password_hash`
- Methods: `registerUser()`, `loginUser()`, `updateProfile()`
- Logic for validating email format and encrypting passwords
- API endpoints: `POST /signup`, `POST /login`, `GET /user/profile`
- SQL schema: `users` table with primary/foreign keys and constraints

### HLD vs LLD — Quick Comparison

|Aspect|HLD|LLD|
|---|---|---|
|Level|Macro (big picture)|Micro (detailed)|
|Audience|Architects, senior engineers|Developers|
|Focus|System structure, tech stack|Classes, functions, schemas|
|Analogy|City planning|Building blueprint|
|Output|Architecture diagram|Class diagrams, ERD, API specs|

---

## Client-Server Architecture Basics

Most modern systems follow the **client-server model**.

### Client

- The interface the user interacts with
- Can be a web browser, mobile app, or desktop application
- Sends requests to the server and displays responses

### Server

- Where the main logic resides
- Processes requests, interacts with databases, sends responses
- Can be centralized or distributed across the globe

### Communication Methods

|Method|Use Case|
|---|---|
|HTTP/HTTPS|Most common protocol for requests and responses|
|WebSockets|Real-time communication (chat apps, live dashboards)|
|RPC (Remote Procedure Call)|Client calls server functions as if they were local|

**Example — Food delivery app:**

1. **Client:** You click "Order Pizza."
2. **Server:** Receives the request, checks availability, processes the order, sends confirmation back.

---

## Summary — Key Terms to Remember

- **System Design** — planning how a system's components work and interact
- **Scalability** — ability to handle growth (vertical vs horizontal)
- **Fault Tolerance** — system keeps working despite failures
- **HLD** — architectural blueprint, big-picture view
- **LLD** — detailed, class/module-level design
- **Client-Server Model** — client sends requests, server processes and responds

## Related Notes
