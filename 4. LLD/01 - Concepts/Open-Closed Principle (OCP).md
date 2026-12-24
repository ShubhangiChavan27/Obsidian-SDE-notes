tags: [lld, solid, ocp, cpp]

> [!quote] Definition Software should be **open for extension** and **closed for modification**. You add new behaviour by writing **new code**, not by editing code that already works and is tested.

## C++ words you need

- **Interface:** a class with only pure virtual methods (`= 0`). It is a ==🟡contract==.
- **`override`:** the compiler checks that you are really replacing the parent's method.
- **Polymorphism:** the same call (`method.pay(100)`) runs ==🟡different code depending on the real object.==
- **Virtual destructor:** needed so objects are cleaned up correctly through a base pointer.

---
## 1. The problem: if/else on payment type

```cpp
#include <iostream>
#include <string>

class PaymentService {
public:
    void pay(const std::string& type, double amount) {
        if (type == "UPI")         std::cout << "UPI " << amount << "\n";
        else if (type == "CARD")   std::cout << "Card " << amount << "\n";
        else if (type == "WALLET") std::cout << "Wallet " << amount << "\n";
    }
};

int main() {
    PaymentService service;
    service.pay("UPI", 100);
}
```

Add Net Banking, Pay Later, Crypto and COD, and you edit `PaymentService` **four more times**.

Each edit can break UPI, Card or Wallet, which were already working. A ==🟡typo like `"Upi"` also fails silently.==

---
## 2. The fix: one contract

All payment methods have one thing in common: **pay an amount**.

```cpp
#include <iostream>

class PaymentMethod {                       // the contract
public:
    virtual void pay(double amount) = 0;
    virtual ~PaymentMethod() = default;
};

class UpiPayment : public PaymentMethod {
public:
    void pay(double amount) override { std::cout << "UPI " << amount << "\n"; }
};
class CardPayment : public PaymentMethod {
public:
    void pay(double amount) override { std::cout << "Card " << amount << "\n"; }
};
class WalletPayment : public PaymentMethod {
public:
    void pay(double amount) override { std::cout << "Wallet " << amount << "\n"; }
};

// New methods: only new classes, nothing existing is edited
class NetBankingPayment : public PaymentMethod {
public:
    void pay(double amount) override { std::cout << "NetBanking " << amount << "\n"; }
};
class PayLaterPayment : public PaymentMethod {
public:
    void pay(double amount) override { std::cout << "PayLater " << amount << "\n"; }
};
class CryptoPayment : public PaymentMethod {
public:
    void pay(double amount) override { std::cout << "Crypto " << amount << "\n"; }
};
class CashOnDelivery : public PaymentMethod {
public:
    void pay(double amount) override { std::cout << "COD " << amount << "\n"; }
};

class PaymentService {                      // closed: never changes
public:
    void pay(PaymentMethod& method, double amount) { method.pay(amount); }
};

int main() {
    PaymentService service;
    UpiPayment upi;
    CryptoPayment crypto;
    service.pay(upi, 100);
    service.pay(crypto, 100);
}
```

**Logic:** `PaymentService` knows only `PaymentMethod`. At run time C++ looks at the real object and calls _its_ `pay`. A new method is a new class, and `PaymentService` and `OrderService` stay untouched.

| |if/else|Contract|
|---|---|---|
|Add a method|Edit `PaymentService`|Add a class|
|Risk to old methods|Yes|No|
|`OrderService` edits|Every time|Zero|

This is the **Strategy pattern**: ==🟡interchangeable behaviours behind one interface.==
[[Explicit Override]]

```
void pay(PaymentMethod& method, double amount) {
    method.pay(amount);
}
```
**1. Understand the function parameters**

`PaymentMethod& method`

- `PaymentMethod` → Base class (abstract class/interface).
- `&` → Reference.
- `method` → Parameter name.

It means this function accepts a ==🟡reference to a `PaymentMethod` object (or an object of any derived class).==
This is the benefit of **polymorphism**: one common interface, multiple implementations.

**Interview takeaway:**

- `PaymentMethod&` → Allows us to accept different derived-class objects.
- `virtual` → Enables runtime function selection.
- `method.pay(amount)` → Calls the appropriate derived-class implementation.

One important detail: We use a reference (`&`) to avoid object slicing, which could happen if we passed the base class by value.

---
## 3. Real company example: swapping payment providers

Today you use Razorpay. Six months later the business adds another provider.

```
Bad:   OrderService -> Razorpay            (replacing it is painful)
Good:  OrderService -> PaymentGateway <- RazorpayGateway, StripeGateway
```

```cpp
#include <iostream>

class PaymentGateway {                      // what the system needs
public:
    virtual bool charge(double amount) = 0;
    virtual ~PaymentGateway() = default;
};

class RazorpayGateway : public PaymentGateway {   // how it is done
public:
    bool charge(double amount) override {
        std::cout << "Razorpay charged " << amount << "\n";
        return true;
    }
};
class StripeGateway : public PaymentGateway {
public:
    bool charge(double amount) override {
        std::cout << "Stripe charged " << amount << "\n";
        return true;
    }
};

class CardPayment {
    PaymentGateway& gateway;                // depends on the contract
public:
    explicit CardPayment(PaymentGateway& g) : gateway(g) {}
    bool pay(double amount) { return gateway.charge(amount); }
};

int main() {
    RazorpayGateway razorpay;               // change only this line to switch
    CardPayment card(razorpay);
    card.pay(250);
}
```

> [!tip] Core idea **Separate what the system needs from how it is implemented.**

---

## 4. Things your material doesn't mention but you must know

### Where did the `if/else` go?

Somebody must still turn `"UPI"` into a `UpiPayment`. Keep that decision in **one place**: the startup or wiring code (a factory or registry), not in business logic.

```cpp
#include <iostream>
#include <map>
#include <memory>
#include <string>

class PaymentMethod {
public:
    virtual void pay(double amount) = 0;
    virtual ~PaymentMethod() = default;
};
class UpiPayment : public PaymentMethod {
public:
    void pay(double a) override { std::cout << "UPI " << a << "\n"; }
};
class CryptoPayment : public PaymentMethod {
public:
    void pay(double a) override { std::cout << "Crypto " << a << "\n"; }
};

class PaymentRegistry {
    std::map<std::string, std::unique_ptr<PaymentMethod>> methods;
public:
    void add(const std::string& name, std::unique_ptr<PaymentMethod> m) {
        methods[name] = std::move(m);
    }
    PaymentMethod& get(const std::string& name) { return *methods.at(name); }
};

int main() {
    PaymentRegistry registry;
    registry.add("UPI", std::make_unique<UpiPayment>());
    registry.add("CRYPTO", std::make_unique<CryptoPayment>());  // only this line is new

    registry.get("CRYPTO").pay(100);
}
```

Adding a method now means: write a class and add one `registry.add(...)` line. Business logic stays untouched.

### OCP does not mean "never edit a file"

You still edit the wiring code. You are **designing extension points** so everyday changes don't touch stable logic.

### Don't over-apply it

Don't create interfaces for things that will never vary. Use OCP where change is likely, such as payments, discounts, notifications and databases. Two `if` branches that will never grow don't need a hierarchy.

### OCP only works with LSP

Every new class must keep the contract. If `CashOnDelivery::pay` throws on small amounts, `OrderService` breaks. Related: don't add `refund()` to `PaymentMethod` if COD can't refund. Use a separate `RefundablePayment` interface.

### Other common places for OCP

Discount rules, notification channels, shipping cost strategies and report formats.

---

## Quick revision

> [!summary]
> 
> - Problem: every new feature means editing old code.
> - Fix: depend on an interface, and add new classes.
> - Tool: polymorphism, Strategy pattern, composition.
> - Rule of thumb: "Can I add behaviour without changing stable code?"

> [!question] Practice
> 
> 1. Add `BNPLPayment` and check that `PaymentService` doesn't change.
> 2. Add a `PhonePeGateway` and switch to it by changing one line.
> 3. Why is `virtual ~PaymentMethod() = default;` important?

I'll write the OCP lesson as an Obsidian note with C++ examples, add a few points your material skips, and compile all the code.

I made your OCP note, `OCP_Open_Closed_Principle.md`. All four C++ programs in it compile and run.

It follows your material: the `if/else` problem, the `PaymentMethod` contract, the new payment classes and the Razorpay gateway example.

I added these points that your material skips:

- **Where the `if/else` went:** someone still has to map `"UPI"` to `UpiPayment`. The note shows a small registry, so that decision lives in one wiring spot and not in business logic.
- **OCP doesn't mean never editing a file.** You still edit the wiring code. The goal is to protect stable business logic.
- **Don't over-apply it.** Use it where change is likely, not for every class.
- **OCP depends on LSP.** A new payment class must honour the contract, and a refund method shouldn't be forced onto COD.
- **A table of other places OCP applies:** discounts, notifications, shipping costs and report formats.
- **C++ basics:** pure virtual methods, `override` and virtual destructors, explained before the code.

The practice questions at the end are worth trying, especially switching to `PhonePeGateway` by changing one line.