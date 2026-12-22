# Page 4 — Part 2: `this`, `super`, Access Specifiers and Modifiers

## Section 1 — `this` and `this()`

### 11. What is `this` in Java?

`this` refers to the current object of the class. We use it to access the current object's variables and methods.

```java
class Student {
    String name;

    Student(String name) {
        this.name = name;
    }
}
```

Here, `this.name` refers to the object's variable, and `name` refers to the value passed to the constructor.

### Cross question — Why do we use `this.name = name`?

We use it when the instance variable and parameter have the same name. It helps Java identify which variable belongs to the object.

### Cross question — What happens if we write `name = name`?

Java assigns the parameter to itself. The object's variable remains unchanged.

```java
Student(String name) {
    name = name; // Object's name remains unchanged
}
```

---

### 12. What is `this()` in Java?

`this()` is used to call another constructor of the same class. It helps us reuse constructor code.

```java
class Student {
    String name;

    Student() {
        this("Unknown");
    }

    Student(String name) {
        this.name = name;
    }
}
```

When we write `new Student()`, `this("Unknown")` calls the second constructor and sets the name to `"Unknown"`.

### Cross question — Why do we use `this()`?

We use `this()` to avoid writing the same constructor code again and again.

### Cross question — Can we use `this()` without passing values?

Yes, if the class has a no-argument constructor.

```java
Student() {
    System.out.println("Student created");
}

Student(String name) {
    this();
}
```

### Cross question — Can `this()` call the same constructor again?

No. If a constructor directly or indirectly calls itself, Java gives a compilation error.

### Cross question — Must `this()` be the first statement?

In Java 21 and earlier, yes.

Java 25 allows some statements before `this()`, with restrictions. For simple programs, we can write `this()` first.

---

### 13. What is the difference between `this` and `this()`?

| `this` | `this()` |
|---|---|
| Refers to the current object | Calls another constructor of the same class |
| Used to access the object's variables and methods | Used to call a constructor |

```java
class Student {
    String name;

    Student() {
        this("Rahul");
    }

    Student(String name) {
        this.name = name;
    }
}
```

Here, `this("Rahul")` calls the constructor, and `this.name` refers to the object's variable.

---

# Section 2 — `super` and `super()`

### 14. What is `super` in Java?

`super` is used to access the parent class's variables and methods from the child class.

```java
class Animal {
    String name = "Animal";
}

class Dog extends Animal {
    String name = "Dog";

    void show() {
        System.out.println(super.name);
        System.out.println(this.name);
    }
}
```

When we call `show()`, the output is

```text
Animal
Dog
```

Here, `super.name` refers to the parent class's variable, and `this.name` refers to the child class's variable.

### Cross question — Can we use `super` to call a parent class method?

Yes. We can use `super.methodName()` to call a method of the parent class.

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    void sound() {
        super.sound();
        System.out.println("Dog barks");
    }
}
```

When we call `new Dog().sound()`, the output is

```text
Animal sound
Dog barks
```

### Cross question — Can we access private variables of the parent class using `super`?

No. A child class cannot directly access the private variables of its parent class using `super`.

We can use a public or protected method provided by the parent class to access that data.

---

### 15. What is `super()` in Java?

`super()` is used to call the constructor of the parent class.

```java
class Animal {
    Animal() {
        System.out.println("Animal constructor");
    }
}

class Dog extends Animal {
    Dog() {
        super();
        System.out.println("Dog constructor");
    }
}
```

When we write `new Dog()`, the output is

```text
Animal constructor
Dog constructor
```

Here, `super()` calls the `Animal` constructor.

### Cross question — Can we pass values using `super()`?

Yes. We can pass values to the parent class constructor.

```java
class Animal {
    String name;

    Animal(String name) {
        this.name = name;
    }
}

class Dog extends Animal {
    Dog(String name) {
        super(name);
    }
}
```

```java
Dog d = new Dog("Tom");
System.out.println(d.name);
```

Output

```text
Tom
```

Here, `super(name)` passes `"Tom"` to the parent class constructor.

### Cross question — What happens if we do not write `super()`?

If we do not write `this()` or `super()`, Java automatically calls the parent class's no-argument constructor.

```java
class Animal {
    Animal() {
        System.out.println("Animal created");
    }
}

class Dog extends Animal {
    Dog() {
        System.out.println("Dog created");
    }
}
```

When we write `new Dog()`, the output is

```text
Animal created
Dog created
```

### Cross question — What if the parent class has no no-argument constructor?

We must call a matching parent constructor using `super()` with the required values, directly or through another constructor.

```java
class Animal {
    Animal(String name) {
        System.out.println(name);
    }
}

class Dog extends Animal {
    Dog() {
        super("Tom");
    }
}
```

Without a suitable constructor call, Java gives a compilation error.

### Cross question — Must `super()` be the first statement?

In Java 21 and earlier, yes.

Java 25 allows some statements before `super()`, with restrictions. For simple programs, we can write `super()` first.

---

### 16. What is the difference between `super` and `super()`?

| `super` | `super()` |
|---|---|
| Accesses parent class variables and methods | Calls the parent class constructor |
| Example `super.name` or `super.show()` | Example `super()` or `super("Tom")` |

---

### 17. What is the difference between `this()` and `super()`?

`this()` calls another constructor of the same class.

`super()` calls the constructor of the parent class.

```java
class Animal {
    Animal(String name) {
        System.out.println(name);
    }
}

class Dog extends Animal {
    Dog() {
        this("Tom");
    }

    Dog(String name) {
        super(name);
    }
}
```

When we write `new Dog()`, `this("Tom")` calls the second Dog constructor. Then `super(name)` calls the Animal constructor.

### Cross question — Can we use `this()` and `super()` in the same constructor?

No. We cannot directly write both constructor calls in the same constructor.

```java
Dog() {
    this("Tom");
    // super(); // Compilation error
}
```

The constructor called by `this()` can call `super()`.

---

### 18. What is constructor chaining?

Constructor chaining means calling one constructor from another constructor.

We can use `this()` to call a constructor of the same class and `super()` to call a parent class constructor.

```java
class Student {
    String name;
    int age;

    Student() {
        this("Unknown", 0);
    }

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

Here, the first constructor calls the second constructor. This is constructor chaining.

### Cross question — Are constructors inherited in Java?

No. Constructors are not inherited by child classes.

A child class can call a parent constructor using `super()`.

### Cross question — Can an abstract class have a constructor?

Yes. An abstract class can have a constructor.

When we create an object of its child class, the parent constructor also runs.

```java
abstract class Animal {
    Animal() {
        System.out.println("Animal constructor");
    }
}

class Dog extends Animal {
    Dog() {
        System.out.println("Dog constructor");
    }
}
```

When we write `new Dog()`, both constructors run.

---

# Section 3 — Access Specifiers

### 19. What are access specifiers in Java?

Access specifiers, also called access modifiers, control where we can access a class, variable, method or constructor.

Java has four access levels.

- `public`
- `private`
- `protected`
- Default (no access modifier)

---

### 20. What is `public` in Java?

`public` allows a class member to be accessed from other classes, as long as the class itself is accessible.

```java
class Student {
    public String name = "Rahul";
}
```

```java
Student s = new Student();
System.out.println(s.name);
```

Output

```text
Rahul
```

---

### 21. What is `private` in Java?

`private` allows access within the class where it is declared, including its nested classes.

```java
class Student {
    private int age = 22;

    public int getAge() {
        return age;
    }
}
```

```java
Student s = new Student();
System.out.println(s.getAge());
```

Output

```text
22
```

### Cross question — Why do we use `private`?

We use `private` to control how other classes access and change our data.

For example, we can keep a bank balance private and allow changes through methods that check the amount.

---

### 22. What is `protected` in Java?

`protected` allows access within the same package and in child classes, subject to Java's rules for subclasses in other packages.

```java
class Animal {
    protected String name = "Animal";
}

class Dog extends Animal {
    void show() {
        System.out.println(name);
    }
}
```

Here, the Dog class can access the protected variable of the Animal class.

---

### 23. What is default access in Java?

When we do not write any access modifier, the member gets default access, also called package access.

It can be accessed by classes in the same package.

```java
class Student {
    String name = "Rahul";
}
```

Here, `name` has default access.

### Cross question — Do we write `default` before a variable?

No. We simply leave out the access modifier.

```java
int age = 22;
```

---

### 24. What is the difference between `public`, `private`, `protected` and default?

| Access level | Where we can access it |
|---|---|
| `public` | From other classes if the class is accessible |
| `private` | Within the declaring class and its nested classes |
| `protected` | Within the same package and in child classes under certain rules |
| Default | Within the same package |

---

# Section 4 — Other Modifiers in Java

### 25. What is `static` in Java?

`static` makes a variable or method belong to the class. We can access it using the class name without creating an object.

```java
class Car {
    static int wheels = 4;
}
```

```java
System.out.println(Car.wheels);
```

Output

```text
4
```

### Cross question — Why is `static` used in the main method?

`static` allows the Java runtime to call the traditional main method without creating an object of the class.

```java
public static void main(String[] args) {
    System.out.println("Hello");
}
```

### Cross question — What is the difference between static and instance variables?

A static variable belongs to the class and is shared by its objects.

An instance variable belongs to each object.

```java
class Student {
    String name;
    static String college = "ABC College";
}
```

Each student can have a different name, but the `college` variable is shared.

---

### 26. What is `final` in Java?

`final` is used to prevent a variable from being reassigned, a method from being overridden or a class from being extended.

**Final variable**

A final variable can be assigned only once.

```java
final int age = 22;
// age = 25; // Compilation error
```

**Final method**

A final method cannot be overridden by a child class.

```java
class Animal {
    final void sound() {
        System.out.println("Animal sound");
    }
}
```

**Final class**

A final class cannot be extended by another class.

```java
final class Car {
}
```

### Cross question — Can we create an object of a final class?

Yes. We can create an object of a final class.

```java
Car c = new Car();
```

We just cannot extend the class.

---

### 27. What is `synchronized` in Java?

`synchronized` allows only one thread at a time to run a method or block protected by the same lock.

```java
class Counter {
    int count = 0;

    synchronized void increase() {
        count++;
    }
}
```

Here, only one thread at a time can run `increase()` on the same Counter object.

### Cross question — Why do we use `synchronized`?

We use `synchronized` to control how multiple threads access shared data.

For example, if two threads try to update the same counter, synchronization can help prevent incorrect updates.

---

### 28. What is `volatile` in Java?

`volatile` is used with a variable so that when one thread updates it, other threads reading it can see the updated value.

```java
class Task {
    volatile boolean running = true;
}
```

Here, one thread can change `running` to `false`, and another thread reading it can see that change.

### Cross question — Why do we use `volatile`?

We use `volatile` when multiple threads need to see updates to the same variable.

### Cross question — Does `volatile` make `count++` safe for multiple threads?

No. `count++` involves reading, increasing and writing the value. Multiple threads can still interfere with each other.

We can use `synchronized` or an atomic variable for this.

---

### 29. What is `transient` in Java?

`transient` is used to skip a variable when Java saves an object's fields using default serialization.

```java
import java.io.Serializable;

class Student implements Serializable {
    String name = "Rahul";
    transient String password = "abc123";
}
```

Here, `name` is saved during default serialization, but `password` is skipped.

### Cross question — What is serialization?

Serialization means converting an object's data into a form that can be saved or transferred.

For example, we can save an object's data in a file and read it back later.

---

### 30. What is the difference between access modifiers and other modifiers?

Access modifiers control where we can access a class or its members.

Other modifiers are used for different purposes, such as making a variable static or final.

For example, `public` allows access from other classes when the declaring class is accessible. `static` makes the variable belong to the class.

---

# Small Coding Practice

This program combines `this`, `this()`, `super()`, `private`, `public` and `static`.

```java
class Animal {
    protected String name;

    Animal(String name) {
        this.name = name;
    }
}

class Dog extends Animal {
    private int age;
    static String type = "Dog";

    Dog() {
        this("Tom", 3);
    }

    Dog(String name, int age) {
        super(name);
        this.age = age;
    }

    public void show() {
        System.out.println(name);
        System.out.println(age);
        System.out.println(type);
    }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        d.show();
    }
}
```

**Output**

```text
Tom
3
Dog
```

**How does this program work?**

1. `new Dog()` calls the no-argument Dog constructor.
2. `this("Tom", 3)` calls the second Dog constructor.
3. `super(name)` calls the Animal constructor and sets the name.
4. `this.age = age` sets the age of the Dog object.
5. `d.show()` prints the name, age and type.

---
