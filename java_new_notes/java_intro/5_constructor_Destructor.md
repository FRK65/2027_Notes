# Page 4 — Part 1: Constructor and Destructor in Java

## 1. What is a constructor in Java?

Constructor : A constructor is a special method used to initialize objects. It is called when an object is created.


## 2. When is a constructor called?

A constructor is automatically called when an object is created using the new keyword.
The constructor initializes the instance variables based on the values passed to it (for parameterized constructors) or assigns default values (for the default constructor).

```java
Student s1 = new Student("Rahul");
```

Here, Java creates a Student object and calls its constructor.

## 3. What are the main properties of a constructor?

- A constructor has the same name as the class.
- It has no return type, not even `void`.
- It is called during object creation.
- It can set the starting values of an object.
- A class can have more than one constructor.

### Cross question — What happens if we write `void` before a constructor name?

Java treats it as a method because it has a return type.

```java
class Student {
    void Student() {
        System.out.println("Hello");
    }
}
```

Here, `Student()` is a method.

## 4. What are the types of constructors in Java?

We commonly use two types of constructors.

**No-argument constructor**

It takes no arguments.

```java
Student() {
    System.out.println("Student created");
}
```

**Parameterized constructor**

It takes one or more arguments to set the values of an object.

```java
Student(String name) {
    this.name = name;
}
```

## 5. What is a default constructor?

If we do not write any constructor in a class, Java automatically provides a constructor with no arguments. This is called the default constructor.

```java
class Student {
    String name;
    int age;
}
```

```java
Student s1 = new Student();
```

Here, Java provides the default constructor. Since we have not set any values, `name` is `null` and `age` is `0`.

### Cross question — Is a default constructor the same as a no-argument constructor?

A default constructor is a no-argument constructor provided by Java.

We can also write a no-argument constructor ourselves.

```java
Student() {
    name = "Unknown";
}
```

### Cross question — Does Java provide a default constructor if we write a parameterized constructor?

No. If we write any constructor, Java does not provide a default constructor.

```java
class Student {
    Student(String name) {
        System.out.println(name);
    }
}
```

```java
Student s1 = new Student("Rahul"); // Valid
// Student s2 = new Student();     // Compilation error
```

## 6. What is a parameterized constructor?

A parameterized constructor takes values as arguments when we create an object.

It helps us give different values to different objects.

```java
class Student {
    String name;
    int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

```java
Student s1 = new Student("Rahul", 22);
Student s2 = new Student("Priya", 21);
```

Here, each student gets their own name and age.

## 7. What is constructor overloading?

Constructor overloading means writing multiple constructors in the same class with different parameter lists.

It allows us to create objects in different ways.

```java
class Student {
    String name;
    int age;

    Student() {
        name = "Unknown";
    }

    Student(String name) {
        this.name = name;
    }

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

We can create objects in three ways.

```java
Student s1 = new Student();
Student s2 = new Student("Rahul");
Student s3 = new Student("Priya", 21);
```

### Cross question — How does Java choose which constructor to call?

Java checks the number and types of arguments we pass and finds the matching constructor.

For example, `new Student("Rahul")` calls `Student(String name)`.

### Cross question — Can we overload constructors by changing only parameter names?

No. The parameter types or their order must be different.

```java
Student(String name) { }

// Student(String city) { } // Compilation error
```

Both constructors take one `String`, so Java treats them as the same.

## 8. What is the difference between a constructor and a method?

| Constructor | Method |
|---|---|
| Sets up an object | Performs a task |
| Has the same name as the class | Can have any valid method name |
| Has no return type | Has a return type or `void` |
| Runs when an object is created | Runs when we call it |

```java
class Car {
    String color;

    Car(String color) {
        this.color = color;
    }

    void start() {
        System.out.println("Car started");
    }
}
```

Here, `Car()` is the constructor and `start()` is a method.

## 9. What is a destructor in Java?

Java does not have a destructor like C++.

Java uses garbage collection to free memory used by objects that are no longer reachable by the program.

### Cross question — What is `finalize()` in Java?

`finalize()` is an old method that was used for cleanup before an object’s memory was reclaimed.

Java does not guarantee that it will run. It is deprecated for removal, so we should avoid using it.

### Cross question — Does garbage collection close files automatically?

We should not depend on garbage collection to close files.

We can use `try-with-resources` to close a file automatically when the block finishes.

## 10. Can we have multiple constructors in a class?

Yes. We can have multiple constructors as long as they have different parameter lists.

This is called constructor overloading.

```java
class Car {
    String color;

    Car() {
        color = "White";
    }

    Car(String color) {
        this.color = color;
    }
}
```

```java
Car c1 = new Car();
Car c2 = new Car("Red");
```

Here, `c1` gets the color `"White"` and `c2` gets `"Red"`.

---

**Page 4, Part 1 is complete.**

When you ask for Part 2, we'll cover these topics in order.

1. `this` and `this()`
2. `super` and `super()`
3. Access specifiers
4. Access modifiers and other modifiers such as `static`, `final`, `synchronized`, `volatile` and `transient`

We'll keep the answers short, simple and easy to speak in an interview.
