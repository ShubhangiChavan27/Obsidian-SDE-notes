## 1. Definition

Dependency means **one class uses another class to perform its work**.

==🟡A class can use another class without inheriting from it.==

## 2. Example – Order and OrderService

```
class Order {
public:
    int orderId;
    double amount;
};

class OrderService {
public:
    void placeOrder(Order& order) {
        cout << "Placing order: " << order.orderId;
    }
};

int main() {
    Order order;                  // Object of Order class
    OrderService orderService;    // Object of OrderService class

    orderService.placeOrder(order);
}
```

## 3. How does it work?

**Step 1: Create two separate objects**

```
Order order;
OrderService orderService;
```

- `order` → Object of Order class.
    
- `orderService` → Object of OrderService class.
    

**Step 2: Call the method**

```
orderService.placeOrder(order);
```

- `orderService` calls its member function `placeOrder()`.
    
- `order` is passed as an argument.
    
- `placeOrder()` accepts the Order object by reference.
    

**Step 3: Access Order data**

```
void placeOrder(Order& order) {
    cout << order.orderId;
}
```

OrderService uses the Order object's data to perform its work.

## 4. Visualise the relationship

```
OrderService class
       |
       | placeOrder(Order& order)
       |
       v
   Order object
   - orderId
   - amount
```

==🟡OrderService depends on Order== because it needs an Order object to place an order.

## 5. Important Concepts

| Concept         | Meaning                                                               |
| --------------- | --------------------------------------------------------------------- |
| Dependency      | One class uses another class.                                         |
| Inheritance     | One class inherits properties and methods from another class.         |
| Object          | An instance of a class.                                               |
| Reference (`&`) | Allows a function to work with the original object instead of a copy. |

**Remember:**

- A class can use another class without inheriting from it.
    
- ==🟡Passing an object as a method parameter does not mean inheritance.==
    
- Here, OrderService does not inherit from Order. It simply uses it.

## 6. What is the interviewer testing?

- Can you distinguish dependency from inheritance?
    
- Do you understand how objects of different classes interact?
    
- Can you identify relationships between classes in an LLD design?
    

## 7. Interview Question

**Q: Does OrderService inherit from Order?**

Answer: No. OrderService only uses an Order object as a parameter in its `placeOrder()` method. This is dependency, not inheritance.

**Q: Why use** `**Order& order**` **instead of** `**Order order**`**?**

Answer: Passing by reference avoids creating a copy and allows the method to work with the original object.