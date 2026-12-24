> [!Note]
> In C, we primarily organized code using functions. C++ introduced classes to group related data and functions together, improving encapsulation and reducing unnecessary dependencies. In LLD, we take this a step further by following the **Single Responsibility Principle (SRP)** — each class should have one well-defined responsibility.

**C++ didn't introduce classes simply to avoid cross-connections. ==🟢Classes== introduced ==🟢encapsulation== and a way to organize related data and behaviour together.** This helps reduce unnecessary dependencies.

Let's understand the evolution.

## **1. C – Function-oriented programming**

In C, we primarily organize code around functions.
For example, consider a banking application:

```
int deposit(int balance, int amount) {
    return balance + amount;
}

int withdraw(int balance, int amount) {
    return balance - amount;
}

int checkBalance(int balance) {
    return balance;
}
```

As the application grows:

- Many functions operate on the same data.
- Data is passed between multiple functions.
- Managing dependencies becomes difficult.
- Changes can affect multiple functions.

The problem isn't that functions are bad. The problem is managing a large system with many interconnected functions and shared data.

## **2. C++ – Object-oriented programming**

C++ introduced classes to group related data and functions.
Instead of keeping everything separate:

```
class BankAccount {
private:
    int balance;

public:
    void deposit(int amount) {
        balance += amount;
    }

    void withdraw(int amount) {
        balance -= amount;
    }

    int checkBalance() {
        return balance;
    }
};
```

Now:

- Data and related behaviour are grouped together.
- Data can be protected using access specifiers.
- Objects manage their own state.
- Encapsulation reduces unnecessary dependencies.

**Key concept: ==🟢Encapsulation==**

We group related responsibilities together and control how other parts of the program access them.

## **3. LLD – Single Responsibility Principle (SRP)**

Now comes the next level.
Just because we have classes doesn't mean we should put everything inside one class!

Consider a banking application.
==🟠**Bad design – One class doing everything**==

**BankAccount**
deposit() · withdraw() · calculateInterest() · generateStatement() · sendEmail() · saveToDatabase()

Problem: Too many unrelated responsibilities.
==🟢**Better design – Separate responsibilities**==

| **BankAccount**        | Manages account balance and transactions |
| ---------------------- | ---------------------------------------- |
| **InterestCalculator** | Calculates interest                      |
| **StatementGenerator** | Generates account statements             |
| **EmailService**       | Sends email notifications                |
| **AccountRepository**  | Stores and retrieves account data        |

Separation of concerns

This is the **Single Responsibility Principle (SRP)**.

It says:

> A class should have one reason to change.

For example:
- Interest calculation rules change → `InterestCalculator` changes.
- Email delivery mechanism changes → `EmailService` changes.
- Database implementation changes → `AccountRepository` changes.

==🟢One class shouldn't have to change because of multiple unrelated requirements.==

## **4. The bigger picture**

Think of it as an evolution:

|Stage|Main idea|
|---|---|
|C|Organize code using functions|
|C++ OOP|Group related data and functions into classes|
|LLD|Design classes with clear responsibilities and controlled dependencies|

One more important distinction:

- **Class** = A blueprint grouping data and behaviour.
    
- **SRP** = Each class should have one well-defined responsibility.
    
- ==🟡**Low coupling**== = Classes should have ==🟡minimal== unnecessary ==🟡dependency== on one another.
    
- ==🟡**High cohesion**== = Things ==🟡within== a class should be ==🟡closely related.==
    

**Remember this for LLD interviews:** We don't create a separate class for every function. We create classes around meaningful responsibilities.

> [!NOTE]
> The goal isn't to have more classes. The goal is to have classes that are easier to understand, maintain, test and extend.