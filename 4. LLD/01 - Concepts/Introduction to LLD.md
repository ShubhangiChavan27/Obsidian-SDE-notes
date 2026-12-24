C++ does not have a dedicated `interface` keyword like Java or C#; instead, ==you create an interface using an **abstract class containing only pure virtual functions**==. 

An **abstract class** is ==a restricted blueprint class in object-oriented programming (OOP) that cannot be instantiated directly==. Instead, it serves as a base for other classes to inherit from, allowing you to share common code while forcing subclasses to implement specific behaviors.

A **pure virtual function** in C++ is ==a virtual function declared in a base class that has no implementation there and must be overridden by any concrete derived class==. It is declared by assigning `= 0` at the end of the function declaration

Decoupling in software engineering means ==reducing dependencies between parts of a system so changing one part doesn't break another==. Instead of zero connection, the goal is usually **loose coupling**—components talk through clear contracts or interfaces without knowing each other's internal details.

A **==🟢thread==** is an ==🟡independent path of execution== inside a program. In your system, each customer's order might be handled by its own thread.

A ==🟢**critical section**== is ==🟡code that touches shared data== and must be run by ==🟢only one thread at a time.==

**==🟢Locking==** is how you enforce that, usually with a `mutex` in C++.

**The problem**

Say a wallet has ₹500 and two threads each try to pay ₹400. Both check the balance, both see ₹500, and both deduct. You've spent ₹800 from a ₹500 wallet. This is a **race condition**.

**The fix**

```cpp
#include <mutex>

class Wallet {
    double balance;
    std::mutex mtx;
public:
    explicit Wallet(double b) : balance(b) {}

    bool deduct(double amount) {
        std::lock_guard<std::mutex> lock(mtx);  // lock acquired
        if (balance < amount) return false;     // critical section:
        balance -= amount;                      // check and update together
        return true;
    }                                           // lock released automatically
};
```

The check and the deduction must be under the **same lock**. Locking them separately still lets another thread slip in between.

**Where it applies in your design**

- `WalletPayment` needs it for the balance, as above.
- An in-memory `OrderRepository` needs it, because `std::map` isn't safe for concurrent writes.
- `DiscountService` doesn't, since it only reads its rate. A real "first order only" discount would need protection, or one user could claim it twice with simultaneous orders.

**Keep in mind**

- Keep critical sections small, and avoid holding a lock during slow work like sending email or calling a payment gateway.
- A **deadlock** happens when two threads each hold a lock the other wants. `std::scoped_lock` can acquire several locks safely.
- A mutex only protects threads within one process. With multiple servers, you'd rely on database transactions or row locks.

The board seems to show **several requests reaching the same shared data at once**, and a lock controlling who gets in. Some of the scribbles are unclear, so this is my reading:

- **Arrows converging on the cylinder:** multiple users or threads are trying to update the same database or resource.
- **The bar across it and "critical section":** only one gets in at a time.
- **The lock symbol and "release":** a thread takes the lock, does its work, then releases it so the next one can proceed.
- **OOP and DBMS → ACID → atomic:** your instructor seems to be linking class design with how databases handle the same problem.

**ACID** describes the guarantees of a database transaction:

- **Atomicity:** all steps happen, or none do.
- **Consistency:** data moves from one valid state to another.
- **Isolation:** concurrent transactions don't interfere improperly.
- **Durability:** committed changes survive a crash.

**In your wallet example**

```sql
BEGIN;

SELECT balance FROM wallet
WHERE user_id = 1
FOR UPDATE;                  -- lock this row

-- application checks balance >= 400, otherwise ROLLBACK

UPDATE wallet SET balance = balance - 400 WHERE user_id = 1;
INSERT INTO orders (user_id, amount) VALUES (1, 400);

COMMIT;                      -- save both, release the lock
```

If anything fails before `COMMIT` and the transaction rolls back, you don't lose money without getting an order. That's **atomicity**. The row lock stops a second request from spending the same balance, which supports **isolation**.

**One line for your assignment:** a mutex protects a critical section among threads in one process, while database transactions and locks protect shared data even when many servers are accessing it.

Yes, it's the sketch at the **right end of the horizontal bar**, just left of the word **"release"**, with an arrow pointing down to it. It's roughly drawn, so it can look like a letter.

Read together, the drawing works like a gate:

1. Several threads (the incoming arrows) want the shared resource (the cylinder).
2. One thread **acquires the lock** and enters the **critical section**.
3. The others wait.
4. When it finishes, it **releases the lock**, and one waiting thread gets in.

In the C++ `Wallet` code, `std::lock_guard<std::mutex> lock(mtx);` is the acquire step. You don't see a release line because `lock_guard` unlocks automatically when the function exits, including on an early `return` or an exception.

Written out by hand it would be `mtx.lock();` then the work, then `mtx.unlock();`. That's riskier, because an early return can skip the unlock and leave other threads waiting forever.

**Note: Database locking, partitioning, sharding and Grafana**

- **Database lock:** controls concurrent access to data. A _shared_ lock is for reading, while an _exclusive_ lock is for writing. A _row_ lock blocks less than a _table_ lock, so more requests can run at once.
- **Optimistic vs pessimistic:** pessimistic locking locks first (`SELECT ... FOR UPDATE`). Optimistic locking checks a version number at update time and retries if someone else changed the row.
- **Partitioning:** splits a large table into smaller parts, usually within one database server, such as `orders` by month.
- **Partition lock:** locks only one partition, so work on other partitions can continue. Support and behavior vary by database.
- **Sharding:** splits data across multiple database servers, such as by `user_id` or city. It spreads the load, but transactions across shards are harder.
- **Grafana:** a dashboard and alerting tool. It doesn't lock or shard anything. It displays metrics such as lock waits, deadlocks, slow queries and load on each shard, usually collected by a source like Prometheus.

**In your Swiggy system:** lock a wallet row during payment, partition `orders` by date, shard by city as traffic grows, and watch for lock waits or an overloaded shard in Grafana.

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

