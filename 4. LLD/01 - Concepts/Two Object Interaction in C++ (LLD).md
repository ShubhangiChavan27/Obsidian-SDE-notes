## Definition

Two objects interact when one object uses another object's functionality to perform a task.

There are 3 common ways to establish interaction:

## 1. Object as a Parameter

One object's method accepts another object as an argument.

```
class Payment {
public:
    void pay() {
        cout << "Payment successful";
    }
};

class Order {
public:
    void placeOrder(Payment p) {
        p.pay();
    }
};

int main() {
    Payment p1;
    Order o1;
    o1.placeOrder(p1);
}
```

**Interaction:** Order object receives Payment object as a parameter and calls its method.

**Recognition:** Object passed inside a function call.

## 2. Object Reference (HAS-A / Dependency)

One class maintains another object's reference and calls its methods.

```
class Payment {
public:
    void pay() {
        cout << "Payment successful";
    }
};

class Order {
    Payment* payment;    // Order has a Payment - Dependency injection

public:
    Order(Payment* p) {  //Parameterised constructor - Dependency injection
        payment = p;
    }

    void placeOrder() {
        payment->pay();
    }
};

int main() {
    Payment p1;
    Order o1(&p1);
    o1.placeOrder();
}
```

**Interaction:** Order object calls the Payment object's method using its pointer.

**Recognition:** One class stores another object's reference/pointer.

**LLD usage:** ==🟡Dependency Injection== and Composition.

```
class Order {
    Payment* payment;
};
```

You can read this as:

**Order HAS-A Payment.**

- `Order` is the class.
- `payment` is a pointer member variable.
- `Payment` is the data type (class).
- `payment` holds the address of a Payment object.

This represents a ==🟡**HAS-A relationship (association/dependency)**.==

One important distinction:

- If Order ==🟡simply uses== a Payment object ==🟡temporarily== → dependency.
- If Order ==🟡maintains== a Payment object ==🟡as part of its structure== → HAS-A relationship.
- If Order ==🟡owns== the Payment object's lifetime → potentially composition.

**Interview shortcut:**

- `class A : public B` → A IS-A B (Inheritance).
- `B* obj` inside class A → A HAS-A reference to B (not necessarily ownership).

|Concept|Meaning|Example|
|---|---|---|
|Composition|Owns another object's lifetime|`Payment payment;`|
|Dependency Injection|Receives dependency from outside|`Order(Payment* p)`|
|Association|Objects are connected|`Payment* payment;`|

## 3. Inheritance (IS-A)

One class inherits properties and methods from another class.

```
class Payment {
public:
    void pay() {
        cout << "Payment successful";
    }
};

class UpiPayment : public Payment {
};

int main() {
    UpiPayment p1;
    p1.pay();
}
```

**Interaction:** UpiPayment inherits the functionality of Payment.

**Recognition:** `class Child : public Parent`

**LLD usage:** When a genuine IS-A relationship exists.

---

## Quick Comparison

|Concept|Relationship|Example|
|---|---|---|
|Object as parameter|Uses another object temporarily|`placeOrder(payment)`|
|Object reference|HAS-A / Dependency|`payment->pay()`|
|Inheritance|IS-A|`UpiPayment : Payment`|

## Real-World LLD Example: Order Placement

```
OrderService
    |
    | uses
    v
PaymentService
    |
    | uses
    v
PaymentGateway
```

- OrderService calls PaymentService to process payment.
- PaymentService calls PaymentGateway to communicate with the payment provider.

These classes interact through object references/dependencies.

## Interview Points

1. **Should we use inheritance for every object interaction?**  
    No. Inheritance is appropriate only for an IS-A relationship.
    
2. **What is dependency injection?**  
    Providing an object that a class depends on from outside, rather than creating it internally.
    
3. **What is composition?**  
    ==🟡One object contains or owns another object as part of its structure.==
    
4. **What is the preferred approach in LLD?**  
    Prefer composition and dependency injection for collaborating services. Use inheritance when there is a genuine IS-A relationship.
## Memorisation

- Parameter → Receive another object in a method.
- Reference → Store/use another object's reference.
- Inheritance → Extend another class.
- HAS-A → Composition.
- IS-A → Inheritance.

**Key takeaway:** Object interaction does not require inheritance. Most s==🟡ervice-to-service interactions in LLD use composition and dependency injection.==
