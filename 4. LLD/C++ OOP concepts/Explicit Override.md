[[Open-Closed Principle (OCP)]]
```
public:
 virtual void pay(double amount) = 0;
 virtual ~PaymentMethod() = default;
 };

class UpiPayment : public PaymentMethod {
 public:
 void pay(double amount) override { std::cout << "UPI " << amount << "\n"; }
```

==🟠"Why did we write the `override` keyword? Even if we don't write it, the function will still override the base class function. So why is it explicitly required?"==

Correct! Even if you remove the `override` keyword, C++ will still override the parent class's virtual function.

So why do we write `override` explicitly?

==🟡**Answer: To make the compiler verify that we are actually overriding a parent class function.**==

### **1. Without** `override`

```
class PaymentMethod {
public:
    virtual void pay(double amount) = 0;
};

class UpiPayment : public PaymentMethod {
public:
    void pay(double amount) {
        std::cout << "UPI " << amount << "\n";
    }
};
```

This works. `UpiPayment::pay()` correctly overrides the parent's virtual function.

### **2. With** `override`

```
class UpiPayment : public PaymentMethod {
public:
    void pay(double amount) override {
        std::cout << "UPI " << amount << "\n";
    }
};
```

This also works.

But now the compiler checks whether:

- A function with the same name exists in the parent.
    
- Its parameters match.
    
- Its `const` qualification and other relevant signature details match.
    

### **3. Where does** `override` **actually help?**

Suppose you accidentally write:

```
class PaymentMethod {
public:
    virtual void pay(double amount) = 0;
};

class UpiPayment : public PaymentMethod {
public:
    void pay(int amount) override {
        std::cout << "UPI " << amount << "\n";
    }
};
```

Notice the mistake:

- Parent: `pay(double)`
    
- Child: `pay(int)`
    

==🟡Without `override`, C++ treats `pay(int)` as a separate function. It does NOT override `pay(double)`.==

Your class remains abstract because the parent's pure virtual function is still unimplemented.

With `override`, the ==🟡compiler immediately gives an error because the function does not override anything.==

### **Interview revision**

|Keyword|Purpose|
|---|---|
|`virtual`|Enables runtime polymorphism|
|`override`|Verifies that the child actually overrides a virtual function|
|`= 0`|Makes a function pure virtual|
|`virtual ~PaymentMethod()`|Ensures proper cleanup when deleting a derived object through a base pointer|

**Remember:** ==🟢`override` is not mandatory, but it is a good C++ practice. It catches accidental signature mismatches at compile time.==