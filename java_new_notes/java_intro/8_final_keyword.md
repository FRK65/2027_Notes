# Final Keyword in Java


## 1. What is the `final` keyword in Java?

The `final` keyword is used to prevent changes in different situations.

- **Final variable** — can be assigned only once.
- **Final method** — can not be overridden by a child class. to restrict overriden
- **Final class** — can not be extended by another class.

```java
final int age = 25;
// age = 30; // Compilation error
```

---

## 2. What is a final variable?

When a variable is declared as `final`, we can assign a value to it only once.

After assigning the value, we cannot change it.

```java
class Demo {
    public static void main(String[] args) {
        final int age = 25;

        System.out.println(age);

        // age = 30; // Compilation error
    }
}
```

**Output**

```text
25
```

Here, `age` is final, so we cannot assign another value to it.

### Cross question — Why do we use final variables?

We use final variables when we want a value to stay the same throughout the use of that variable.

For example,

```java
final double PI = 3.14159;
```

We use `final` for values that we do not want to change after assignment.

---

## 3. Can we initialize a final variable inside a constructor?

Yes. We can assign a value to a final instance variable inside a constructor.

Each object can have a different value, but we can assign it only once for that object.

```java
class Student {
    final int age;

    Student(int age) {
        this.age = age;
    }

    public static void main(String[] args) {
        Student s1 = new Student(22);
        Student s2 = new Student(25);

        System.out.println(s1.age);
        System.out.println(s2.age);
    }
}
```

**Output**

```text
22
25
```

Here, both objects have different ages. Once assigned, their ages cannot be changed.

### Cross question — Can we initialize a final variable multiple times?

No. A final variable can be assigned only once.

```java
final int a = 10;
// a = 20; // Compilation error
```

We can also declare a local final variable first and assign it later.

```java
final int a;
a = 10;
```

This is valid because we have assigned the value only once.

---

## 4. Can we use `final` with reference variables?

Yes. We can declare a reference variable as final.

Once we assign an object to it, we cannot make that variable refer to another object.

However, we can still change the object's data if the object allows it.

```java
class Student {
    String name = "Rahul";

    public static void main(String[] args) {
        final Student s1 = new Student();

        s1.name = "Priya"; // Allowed

        System.out.println(s1.name);

        // s1 = new Student(); // Compilation error
    }
}
```

**Output**

```text
Priya
```

Here, we can change the `name` of the object.

We cannot assign a new Student object to `s1` because `s1` is final.

### Cross question — Does `final` make an object immutable?

No. `final` prevents us from changing the reference.

The object's data can still change if the object allows it.

An immutable object is an object whose state cannot change after it is created.

---

## 5. Can we declare an array as final?

Yes. We can declare an array reference as final.

We can change the values inside the array, but we cannot assign a new array to the same final variable.

```java
class Demo {
    public static void main(String[] args) {
        final int[] arr = {10, 20, 30};

        arr[0] = 100;

        System.out.println(arr[0]);

        // arr = new int[5]; // Compilation error
    }
}
```

**Output**

```text
100
```

Here, we changed the first value of the array.

We cannot make `arr` refer to another array.

---

## 6. What is a final method?

A final method is a method that cannot be overridden by a child class.

We use `final` with a method when we want to prevent child classes from changing its implementation.

```java
class Animal {
    final void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    public static void main(String[] args) {
        Dog d = new Dog();
        d.sound();
    }
}
```

**Output**

```text
Animal sound
```

Here, `sound()` is a final method. The Dog class can call it, but it cannot override it.

### Cross question — Can we override a final method?

No. If we try to override a final method, Java gives a compilation error.

```java
class Animal {
    final void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    // void sound() { // Compilation error
    //     System.out.println("Dog barks");
    // }
}
```

### Cross question — Why do we use final methods?

We use final methods when we want to stop child classes from changing how a particular method works.

---

## 7. Can we overload a final method?

Yes. We can overload a final method.

Method overloading means having methods with the same name but different parameter lists.

```java
class Calculator {
    final int add(int a, int b) {
        return a + b;
    }

    final int add(int a, int b, int c) {
        return a + b + c;
    }

    public static void main(String[] args) {
        Calculator c = new Calculator();

        System.out.println(c.add(10, 20));
        System.out.println(c.add(10, 20, 30));
    }
}
```

**Output**

```text
30
60
```

Here, both methods are final, but they take different numbers of arguments.

### Cross question — Can we override and overload a final method?

- **Override** — No.
- **Overload** — Yes.

---

## 8. What is a final class?

A final class is a class that cannot be extended by another class.

We use `final` with a class when we want to prevent inheritance.

```java
final class Car {
    void start() {
        System.out.println("Car started");
    }
}
```

We cannot extend the Car class.

```java
// class BMW extends Car { } // Compilation error
```

### Cross question — Can we create an object of a final class?

Yes. We can create an object of a final class.

```java
class Main {
    public static void main(String[] args) {
        Car c = new Car();
        c.start();
    }
}
```

**Output**

```text
Car started
```

### Cross question — Can a final class have a constructor?

Yes. A final class can have a constructor.

```java
final class Car {
    String color;

    Car(String color) {
        this.color = color;
    }
}
```

The constructor sets the color of the Car object.

### Cross question — Give an example of a final class in Java.

The `String` class is a final class in Java.

We can create String objects, but we cannot extend the String class.

---

## 9. Can we declare an interface as final?

No. We cannot declare an interface as final.

An interface is used to define a contract that classes can implement.

Java does not allow the `final` keyword with an interface.

```java
// final interface Vehicle { } // Compilation error
```

### Cross question — Can we declare a default method in an interface as final?

No. Java does not allow final methods inside an interface.

A class implementing the interface can override a default method.

```java
interface Vehicle {
    default void start() {
        System.out.println("Vehicle started");
    }
}
```

---

## 10. Can we declare an abstract class as final?

No. We cannot declare an abstract class as final.

An abstract class can be extended by a child class.

A final class cannot be extended.

```java
// abstract final class Animal { } // Compilation error
```

### Cross question — Why can't a class be both abstract and final?

An abstract class is used as a base for child classes.

A final class prevents other classes from extending it.

Java does not allow both together.

### Cross question — Can an abstract method be final?

No.

An abstract method needs an implementation in a concrete child class.

A final method cannot be overridden.

```java
abstract class Animal {
    // abstract final void sound(); // Compilation error
}
```

---

## 11. When should we use `final` with variables, methods and classes?

**With variables**

We use `final` when we want to assign a value only once.

```java
final int MAX_SIZE = 100;
```

**With methods**

We use `final` when we want to prevent a child class from overriding a method.

```java
final void display() {
    System.out.println("Hello");
}
```

**With classes**

We use `final` when we want to prevent other classes from extending the class.

```java
final class Demo {
}
```

---

## 12. Can we use `static` and `final` together?

Yes. We can use `static` and `final` together.

A static final variable belongs to the class and can be assigned only once.

We commonly use it to define constant values.

```java
class Circle {
    static final double PI = 3.14159;

    public static void main(String[] args) {
        System.out.println(Circle.PI);
    }
}
```

**Output**

```text
3.14159
```

Here, `PI` belongs to the class, and its value cannot be reassigned.

### Cross question — What is the difference between `final` and `static final`?

A final instance variable belongs to an object and can be assigned only once.

A static final variable belongs to the class and can be assigned only once.

```java
class Student {
    final int rollNumber;
    static final String COLLEGE = "ABC College";

    Student(int rollNumber) {
        this.rollNumber = rollNumber;
    }
}
```

Here, each student can have a different roll number, but all students share the same college value.

### Cross question — Can a static method be final?

Yes. We can declare a static method as final.

```java
class Demo {
    static final void show() {
        System.out.println("Hello");
    }
}
```

A child class cannot hide this method by declaring a static method with the same signature.

---

## 13. Can we use `final` and `volatile` together?

No. Java does not allow us to declare a variable as both final and volatile.

```java
class Demo {
    // final volatile int count = 10; // Compilation error
}
```

- `final` means the variable can be assigned only once.
- `volatile` is used when threads need to see changes made to a variable.

Java does not allow both keywords on the same field.

---

## 14. Can we use `final` and `transient` together?

Yes. We can use `final` and `transient` together.

`final` means the variable can be assigned only once.

`transient` means the field is skipped during default object serialization.

```java
import java.io.Serializable;

class Student implements Serializable {
    String name = "Rahul";
    final transient int temporaryId = 101;
}
```

Here, `temporaryId` is final, and it is skipped during default serialization.

### Cross question — What happens to a transient variable when we read the saved object back?

During default deserialization, the skipped field normally gets its default value.

For example, the `int` field above would be `0` after default deserialization.

### Cross question — What is serialization?

Serialization means converting an object's data into a form that we can save or transfer.

For example, we can save a Student object's data in a file.

---

## 15. Can we use `final` and `synchronized` together?

Yes. We can declare a method as both final and synchronized.

- `final` prevents a child class from overriding the method.
- `synchronized` allows only one thread at a time to hold the lock used by the method.

```java
class Counter {
    int count = 0;

    final synchronized void increase() {
        count++;
    }
}
```

Here, a child class cannot override `increase()`.

Only one thread at a time can run this method on the same Counter object.

---

## 16. Can we use `final` with local variables?

Yes. We can declare a variable inside a method as final.

Once we assign a value to it, we cannot assign another value.

```java
class Demo {
    void show() {
        final int number = 10;

        System.out.println(number);

        // number = 20; // Compilation error
    }
}
```

### Cross question — Can we use `final` with method parameters?

Yes. We can declare a method parameter as final.

```java
class Demo {
    void show(final int number) {
        System.out.println(number);

        // number = 20; // Compilation error
    }
}
```

Here, we cannot assign another value to `number` inside the method.

---

## 17. Does `final` make a variable thread safe?

A final variable cannot be reassigned after its initial assignment.

If it refers to an object, the object's data can still change. We need to consider how threads use that data.

```java
class Counter {
    int count = 0;
}

class Demo {
    public static void main(String[] args) {
        final Counter c = new Counter();

        c.count = 10; // Allowed
    }
}
```

Here, `c` is final, but `count` can still change.

### Cross question — Why do we use final fields in immutable classes?

We often use final fields in immutable classes because we do not want their values or references to be reassigned after initialization.

We also need to make sure the object's data cannot be changed through other methods or references.

---

## 18. Can we declare a constructor as final?

No. We cannot declare a constructor as final.

Constructors are not inherited by child classes, so there is no need to prevent them from being overridden.

```java
class Student {
    // final Student() { } // Compilation error
}
```

---

## 19. Does using `final` make a program faster?

Using `final` does not guarantee that a program will run faster.

The JVM can optimize code in different ways during execution.

We mainly use `final` to control reassignment, method overriding and inheritance.

---

## 20. What is the difference between `final`, `finally` and `finalize()`?

**`final`**

Used with variables, methods and classes.

```java
final int age = 25;
```

**`finally`**

Used with `try` and `catch`. The finally block normally runs when we leave the try or catch block, whether an exception occurs or not.

```java
try {
    System.out.println("Try block");
} finally {
    System.out.println("Finally block");
}
```

**`finalize()`**

An old Java method used for cleanup before memory is reclaimed.

Java does not guarantee that this method will run. It is deprecated for removal, so we should avoid using it.

### Cross question — Are `final`, `finally` and `finalize()` related?

They have similar names, but each has a different purpose.

- `final` controls reassignment, overriding and inheritance.
- `finally` is used for code that should normally run after a try or catch block.
- `finalize()` is an old cleanup method.

---

# Small Coding Practice

Try writing this program yourself.

```java
final class Student {
    final String name;
    static final String COLLEGE = "ABC College";

    Student(String name) {
        this.name = name;
    }

    final void show() {
        System.out.println(name);
        System.out.println(COLLEGE);
    }

    public static void main(String[] args) {
        Student s1 = new Student("Rahul");
        Student s2 = new Student("Priya");

        s1.show();
        s2.show();
    }
}
```

**Output**

```text
Rahul
ABC College
Priya
ABC College
```

### How does this program work?

1. `final class Student` prevents another class from extending Student.
2. `final String name` allows each student's name to be assigned only once.
3. `static final String COLLEGE` gives us one shared college value.
4. The constructor sets the name of each student.
5. `final void show()` is a method that cannot be overridden.
6. `s1.show()` and `s2.show()` print the student details.

---

# Quick Revision

| Question | Simple answer |
|---|---|
| What is `final`? | Used to prevent reassignment, overriding or inheritance. |
| Final variable? | Can be assigned only once. |
| Final method? | Cannot be overridden. |
| Final class? | Cannot be extended. |
| Can we change a final object's data? | Yes, if the object allows it. |
| Can we change a final array's values? | Yes. |
| Can we overload a final method? | Yes. |
| Can an abstract class be final? | No. |
| Can an interface be final? | No. |
| Can we use static and final together? | Yes. |
| Can we use final and volatile together? | No. |
| Can we use final and transient together? | Yes. |
| Can we use final and synchronized together? | Yes. |
| Can a constructor be final? | No. |

**Your `final` notes are ready.** The main corrections were about final interfaces, `final` with `volatile`, and the claim that final variables automatically make objects thread safe.

When you share your `volatile` and `transient` notes, we'll follow this same format.
