# OOP in Java — Page 1


## 1. What is OOP?

OOP stands for **Object-Oriented Programming**. It is a way of writing programs by organizing code around objects.

An object contains data and methods that work with that data.

### Cross question — What are the four main principles of OOP?

The four main principles are **encapsulation, abstraction, inheritance and polymorphism**.

# Encapsulation

## 1. What is encapsulation?

Encapsulation is one of the core principles of Object-Oriented Programming (OOP). It refers to the practice of keeping fields (attributes) private and providing access to them via public methods, often known as getters and setters.

The main purpose of encapsulation is to protect the internal state of an object and ensure that the object's data is modified only through well-defined interfaces.

In simple terms, encapsulation helps to hide the internal details of an object from the outside world and provides a controlled access mechanism.

```java
class BankAccount {
    private int balance = 0;

    public void deposit(int amount) {
        if (amount > 0) {
            balance += amount;
        }
    }

    public int getBalance() {
        return balance;
    }
}
```

Here, other code cannot directly change `balance`. It can use `deposit()` to add money and `getBalance()` to read the amount.

## 7. Why do we use encapsulation?

Encapsulation lets us control how an object's data is used.

For example, the `deposit()` method checks that the amount is positive before changing the balance. We can also change the internal code later while keeping the same methods for other classes to use.

### Cross question — Does encapsulation mean making every field private?

No. Private fields are common, but the main idea is to control access to an object's data. 
We choose access based on what the class needs to expose.

---

# Real-life Example of Encapsulation
Let's consider the example of a Bank Account.

The balance of a bank account should not be directly accessible or modifiable by just anyone. 
The balance is a private field, and we only want to allow access to it through specific methods 
(like deposit, withdraw, or check balance).

These methods (called "getters" and "setters") provide controlled access to the account balance. 
For example, you can deposit money or withdraw money, but there could be checks in place 
(e.g., you can’t withdraw more money than you have).

#  Why is Encapsulation Useful?

**Data Protection**: By making fields private, you prevent external code from accessing or 
modifying the internal state directly. This ensures that the object’s data can only be modified 
via controlled methods.

**Flexibility**: If you later want to change how the balance is calculated or add additional validation, 
you can do so without changing the interface that users of the BankAccount class rely on.

**Maintainability**: Encapsulation allows for better maintainability. 
You can change the internal implementation (e.g., how the balance is calculated) 
without affecting external classes that use your object.

---

# Abstraction

## 8. What is abstraction?

Abstraction means showing what an object can do while hiding the details of how it does it.

For example, we can call `car.start()` without needing to know every step that happens inside the car.

## 9. How do we use abstraction in Java?

We commonly use abstract classes and interfaces.

### Abstract class example

```java
abstract class Animal {
    abstract void sound();

    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Barks");
    }
}
```

`Animal` says that an animal has a `sound()` behaviour. `Dog` provides the implementation.

### Interface example

```java
interface Alarm {
    void ring();

    default void test() {
        System.out.println("Testing alarm");
    }
}

class PhoneAlarm implements Alarm {
    @Override
    public void ring() {
        System.out.println("Phone alarm ringing");
    }
}
```

The `Alarm` interface requires `ring()`. It also provides a default method called `test()`.

## 10. What is an abstract class?

An abstract class is a class we cannot create an object from directly. It can contain methods with or without an implementation.

A child class can extend it and implement its abstract methods.

```java
abstract class Animal {
    abstract void sound();
}
```

### Cross question — Can an abstract class have a constructor?

Yes. Its constructor runs when we create an object of a concrete child class.

## 11. What is an interface?

An interface defines methods that a class agrees to provide. Interfaces can also contain default and static methods with implementations.

```java
interface Printable {
    void print();
}

class Report implements Printable {
    public void print() {
        System.out.println("Printing report");
    }
}
```

Here, `Report` implements `Printable` and provides the `print()` method.

### Cross question — Can an interface have a method with an implementation?

Yes. An interface can have default and static methods with implementations. It can also have private helper methods in modern Java.

### Cross question — Can a class implement more than one interface?

Yes. A class can implement multiple interfaces.

---

# Inheritance

## 12. What is inheritance?

Inheritance lets one class receive accessible fields and methods from another class.

The existing class is called the **parent class** or **superclass**. The new class is called the **child class** or **subclass**.

```java
class Animal {
    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Barking");
    }
}
```

A `Dog` object can use both `eat()` and `bark()`.

## 13. Why do we use inheritance?

We use inheritance when one class is a specific type of another class and can reuse its behaviour.

For example, a Dog is an Animal, so `Dog` can extend `Animal`.

### Cross question — Does Java support multiple inheritance through classes?

No. A Java class can extend only one class directly. It can implement multiple interfaces.

---

# Polymorphism

## 14. What is polymorphism?

Polymorphism means that the same method call can behave differently depending on the object that receives it.

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Barks");
    }
}

class Cat extends Animal {
    @Override
    void sound() {
        System.out.println("Meows");
    }
}
```

```java
Animal animal = new Dog();
animal.sound();
```

Output

```text
Barks
```

The reference type is `Animal`, but the object is a `Dog`, so Java runs the Dog version of `sound()`.

## 15. What is method overriding?

Method overriding happens when a child class provides its own version of an inherited method using the same method signature.

```java
class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Barks");
    }
}
```

Here, `Dog` overrides `Animal`'s `sound()` method.

## 16. What is method overloading?

Method overloading means having methods with the same name but different parameter lists.

```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}
```

Here, `add()` is overloaded because the methods take different numbers of arguments.

### Cross question — What is the difference between overloading and overriding?

**Overloading** uses the same method name with different parameters, usually within a class.

**Overriding** gives a child class its own version of an inherited method with the same signature.

## 17. What is runtime polymorphism?

Runtime polymorphism happens when an overridden method is chosen while the program is running, based on the actual object.

```java
Animal animal = new Dog();
animal.sound();
```

Java runs `Dog`'s `sound()` method because the object is a Dog.

### Cross question — Does overloading use runtime polymorphism?

Overloading is normally resolved by the compiler using the method arguments. Overriding is the common example of runtime polymorphism.

## 18. What is upcasting?

Upcasting means using a parent type to refer to a child object.

```java
Animal animal = new Dog();
```

Here, `animal` is an Animal reference that points to a Dog object.

---

# Quick Interview Revision

| Question | Simple answer |
|---|---|
| What is OOP? | A way of organizing programs around objects that contain data and methods. |
| What are the four principles of OOP? | Encapsulation, abstraction, inheritance and polymorphism. |
| What is a class? | A blueprint for creating objects. |
| What is an object? | An instance of a class. |
| What is object state? | The current values of its fields. |
| What is object behaviour? | The actions it can perform through methods. |
| What is encapsulation? | Keeping data and its related methods together, with controlled access to the data. |
| What is abstraction? | Showing what something does while hiding how it works. |
| What is inheritance? | A way for one class to receive accessible fields and methods from another class. |
| What is polymorphism? | The same method call can behave differently for different objects. |
| What is method overloading? | Same method name, different parameter lists. |
| What is method overriding? | A child class provides its own version of an inherited method. |
| Can an interface have implemented methods? | Yes. It can have default and static methods. |
| Can a Java class extend two classes? | No. It can extend one class and implement multiple interfaces. |

**Page 1 covers the OOP basics and its four principles.** Next, you can share your notes on inheritance or whichever OOP topic you’ve studied next.
