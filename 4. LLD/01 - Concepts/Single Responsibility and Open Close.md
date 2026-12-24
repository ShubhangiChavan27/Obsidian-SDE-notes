# LLD Intro: Food Ordering System

**Single Responsibility Principle (SRP)**  
A class should have one reason to change. The original `OrderService` calculated totals, applied discounts, took payments, saved orders and sent SMS and email.

**Open/Closed Principle (OCP)**  
Classes should be **open for extension but closed for modification**: you add behavior with new code instead of editing working code. An `if/else` on payment type breaks this. With a `PaymentMethod` interface, net banking is just a new `NetBankingPayment` class, plus registering or passing it in. `OrderService` doesn't change.

**Class design**

|Class|Responsibility|
|---|---|
|`OrderService`|Coordinates the order flow|
|`PaymentService`|Processes payment through UPI, card or wallet|
|`DiscountService`|Applies discounts, such as 10% for new users|
|`NotificationService`|Sends SMS and email|
|`OrderRepository`|Saves orders|

**Patterns:** Strategy makes behaviors interchangeable, Repository hides the database, and dependency injection supplies a class's collaborators from outside.

**Concurrency**

- A **thread** is an independent path of execution.
- A **critical section** is code using shared data that only one thread should run at a time.
- A **race condition** happens when the result depends on thread timing, such as two payments spending the same wallet balance.
- A **lock (mutex)** is acquired before the critical section and released after it.
- A **deadlock** is when threads wait on each other's locks forever.

**ACID**

- **Atomicity:** all steps happen, or none do.
- **Consistency:** data stays valid.
- **Isolation:** concurrent transactions don't interfere improperly.
- **Durability:** committed data survives a crash.

**Database scaling and monitoring**

- **Shared and exclusive locks:** used for reading and writing respectively.
- **Pessimistic locking:** lock first, then update.
- **Optimistic locking:** check a version while updating, and retry on conflict.
- **Partitioning:** splits a table into parts, usually within one server. A partition lock affects only one part.
- **Sharding:** splits data across servers.
- **Grafana:** shows metrics and alerts, such as lock waits and overloaded shards. It doesn't do the locking itself.

**Production points:** handle payment callbacks, use idempotency keys to prevent double charges, and send notifications through a queue.