# Page 3 — Data Members, Methods, Data Types, Wrapper Classes and Type Casting

# Part 1 — Data Members, Methods and Data Types

## 1. What are data members in Java?

Data members are variables declared inside a class but outside its methods and constructors. They store the data related to a class or its objects.

```java
class Car {
    String color;
    String model;
    static int wheels = 4;
}
```

Here, `color` and `model` are data members, but `wheels` is shared.

### Cross question — What are instance and static data members?

**Instance data members** belong to individual objects. Each object can have its own values.

**Static data members** belong to the class. They are shared by the objects of that class.

---

## 2. What is a method in Java?

A method is a block of code that performs a particular task. It can use or change the data of an object.

### Cross question — What is the difference between a data member and a method?

A data member stores data. A method performs a task.

For example, in a `Car` class, `color` stores the car's color and `start()` starts the car.

---

## 3. What are data types in Java?

A data type tells Java what kind of value a variable can hold.

For example,

```java
int age = 25;
double price = 99.50;
boolean isActive = true;
```

Java has two main types of data types.

- Primitive data types
- Reference data types

---

## 4. What are primitive data types in Java?

Primitive data types are the basic types used to store simple values, such as numbers, characters and true or false values.

Java has 8 primitive data types.

| Data type | Example |
|---|---|
| `byte` | `byte a = 10;` |
| `short` | `short a = 1000;` |
| `int` | `int a = 25000;` |
| `long` | `long a = 9000000000L;` |
| `float` | `float a = 10.5f;` |
| `double` | `double a = 99.99;` |
| `char` | `char a = 'A';` |
| `boolean` | `boolean a = true;` |

### Cross question — Why do we use `f` with float and `L` with long?

We use `f` to tell Java that a decimal value is a `float`.

We use `L` to mark a whole number as a `long`. It is especially useful when the number is too large for an `int`.

```java
float price = 10.5f;
long population = 9000000000L;
```

---

## 5. What are reference data types in Java?

Reference data types are types used to refer to objects. A reference variable can also hold `null`, meaning it currently refers to no object.

Examples include `String`, arrays and objects of classes we create.

```java
String name = "John";
int[] numbers = {10, 20, 30};
```

Here, `name` refers to a String object, and `numbers` refers to an array object.

### Cross question — What is the difference between primitive and reference data types?

A primitive variable stores a simple value. A reference variable stores a reference to an object.

```java
int age = 25;
String name = "John";
```

Here, `age` stores the value `25`. The variable `name` refers to a String object containing `"John"`.

| Primitive | Reference |
|---|---|
| Stores a simple value | Refers to an object |
| Examples include `int`, `char` and `boolean` | Examples include `String`, arrays and `Car` |
| Cannot hold `null` | Can hold `null` |

---

## 6. What is `null` in Java?

`null` means a reference variable is not referring to any object.

```java
String name = null;
```

Here, `name` does not refer to a String object.

### Cross question — Can a primitive variable be `null`?

No. Primitive variables cannot hold `null`.

```java
int age = null;      // Compilation error
Integer age2 = null; // Valid
```

---

## 7. What are the default values of data members?

When we create an object, Java gives its fields default values if we have not provided values ourselves. Static fields also receive default values.

| Data type | Default value |
|---|---|
| `byte`, `short`, `int`, `long` | `0` |
| `float`, `double` | `0.0` |
| `char` | `'\u0000'` |
| `boolean` | `false` |
| Reference types | `null` |

### Cross question — Do local variables also get default values?

No. A local variable declared inside a method must be assigned a value before we use it.

```java
void show() {
    int age;
    // System.out.println(age); // Compilation error
    age = 25;
    System.out.println(age);
}
```

# Part 2 — Wrapper Classes

## 8. What is a wrapper class in Java?

A wrapper class gives us an object form of a primitive value.

For example, `int` is a primitive type and `Integer` is its wrapper class.

```java
int a = 10;
Integer b = 10;
```

Here, `a` is a primitive value and `b` refers to an Integer object.

---

## 9. What are the 8 wrapper classes in Java?

| Primitive type | Wrapper class |
|---|---|
| `byte` | `Byte` |
| `short` | `Short` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `char` | `Character` |
| `boolean` | `Boolean` |

---

## 10. Why do we need wrapper classes in Java?

We need wrapper classes when Java requires objects, such as when using collections like `ArrayList`.

Wrapper classes also give us useful methods to work with values.

For example,

```java
Integer number = 10;
int value = Integer.parseInt("100");
```

### Cross question — Why can't we use `int` directly in an ArrayList?

An `ArrayList` stores objects. We use `Integer` to store whole numbers in it.

```java
import java.util.ArrayList;

class Demo {
    public static void main(String[] args) {
        ArrayList<Integer> numbers = new ArrayList<>();
        numbers.add(10);
        numbers.add(20);

        System.out.println(numbers);
    }
}
```

Output

```text
[10, 20]
```

Java automatically converts `10` and `20` into Integer values when we add them.

---

## 11. What is autoboxing in Java?

Autoboxing happens when Java automatically converts a primitive value into its wrapper object form.

```java
int a = 10;
Integer b = a;
```

Here, Java automatically converts the `int` value into an `Integer`.

---

## 12. What is unboxing in Java?

Unboxing happens when Java automatically converts a wrapper object into its primitive value.

```java
Integer a = 10;
int b = a;
```

Here, Java gets the `int` value from the `Integer` object.

### Cross question — What happens if we unbox `null`?

Java throws a `NullPointerException` because there is no object from which to get the primitive value.

```java
Integer a = null;
int b = a; // NullPointerException
```

---

## 13. How can we create a wrapper object?

We can use `valueOf()` or let Java do autoboxing.

```java
Integer a = Integer.valueOf(10);
Integer b = 20;
Character c = Character.valueOf('A');
```

Older Java code may use constructors like `new Integer(10)`. These constructors are deprecated. Use `valueOf()` or autoboxing in new code.

---

## 14. What is the difference between `parseInt()` and `valueOf()`?

Both can convert a String containing a whole number.

`parseInt()` returns an `int`. `valueOf()` returns an `Integer`.

```java
int a = Integer.parseInt("100");
Integer b = Integer.valueOf("100");
```

### Cross question — What happens if we use `parseInt("Hello")`?

Java throws a `NumberFormatException` because `"Hello"` cannot be converted into a whole number.

---

## 15. What are some useful methods of wrapper classes?

Wrapper classes provide methods to convert or check values.

```java
int a = Integer.parseInt("100");
Double b = Double.valueOf("3.14");
boolean c = Character.isDigit('5');
```

- `parseInt()` converts a String into an `int`.
- `valueOf()` can return a wrapper object.
- `isDigit()` checks whether a character is a digit.

Here, `c` will be `true`.

# Part 3 — Type Casting

## 16. What is type casting in Java?

Type casting means converting a value from one type to another.

For example, we can convert an `int` into a `double`.

```java
int a = 10;
double b = a;
```

Java commonly uses two kinds of numeric conversions.

- Widening conversion
- Narrowing conversion

---

## 17. What is implicit type casting?

Implicit type casting is also called widening conversion.

Java does this conversion automatically when the source and target types allow it.

```java
int a = 100;
double b = a;

System.out.println(b);
```

Output

```text
100.0
```

Here, Java automatically converts `int` into `double`.

A common widening order is

```text
byte → short → int → long → float → double
```

`char` can also be converted to `int`, `long`, `float` or `double`.

### Cross question — Does widening always happen without losing data?

No. Some conversions, such as `int` to `float` or `long` to `double`, can lose precision.

Precision means how accurately the original number is represented.

---

## 18. What is explicit type casting?

Explicit type casting is also called narrowing conversion.

We use it when we want to convert a value to a type that may not be able to hold the full original value. We tell Java which type we want using a cast.

```java
double a = 100.99;
int b = (int) a;

System.out.println(b);
```

Output

```text
100
```

Here, `(int)` tells Java to convert the value into an integer. The decimal part is removed.

### Cross question — Why does Java need an explicit cast here?

Because the conversion may lose information. Java asks us to make the conversion clear in our code.

### Cross question — Does casting a double to an int round the number?

No. For ordinary values within the `int` range, it removes the decimal part and moves toward zero.

```java
System.out.println((int) 10.99);
System.out.println((int) -10.99);
```

Output

```text
10
-10
```

---

## 19. What is the difference between implicit and explicit type casting?

| Implicit casting | Explicit casting |
|---|---|
| Java does it automatically | We write the cast ourselves |
| Also called widening | Also called narrowing |
| Example `int` to `double` | Example `double` to `int` |
| Some conversions can lose precision | Can lose part of the value |

```java
int a = 10;
double b = a;       // Implicit

double x = 10.75;
int y = (int) x;    // Explicit
```

---

## 20. What happens if we cast a large value to a smaller type?

The result can change because the smaller type may not have enough space for the original value.

```java
int a = 130;
byte b = (byte) a;

System.out.println(b);
```

Output

```text
-126
```

A `byte` can store values from `-128` to `127`. When we cast `130` to `byte`, Java keeps the lowest 8 bits, which represent `-126`.

---

## 21. Can we convert `boolean` into `int`?

No. Java does not allow casting between `boolean` and numeric types.

```java
boolean a = true;
// int b = (int) a; // Compilation error
```

---

## 22. What is reference type casting?

Reference type casting means treating an object reference as another compatible reference type.

For example,

```java
class Animal {}

class Dog extends Animal {}

class Demo {
    public static void main(String[] args) {
        Dog dog = new Dog();
        Animal animal = dog;
        Dog dogAgain = (Dog) animal;
    }
}
```

Here, a `Dog` can be referred to as an `Animal` because `Dog` extends `Animal`.

### Cross question — What is upcasting?

Upcasting means assigning a child class reference to a parent class variable. Java can do this automatically.

```java
Animal animal = new Dog();
```

### Cross question — What is downcasting?

Downcasting means casting a parent class reference back to a child class type.

```java
Dog dog = (Dog) animal;
```

This works when the object is actually compatible with `Dog`. Otherwise, Java can throw a `ClassCastException`.

You can study this again when we cover inheritance.

---

# Page 3 — Revision Summary

You have **22 main questions**, plus cross questions.

The most important points to remember are

- **Data member** stores data.
- **Method** performs a task.
- **Primitive** stores a simple value.
- **Reference** refers to an object.
- **Wrapper class** gives a primitive value an object form.
- **Autoboxing** converts a primitive into its wrapper form.
- **Unboxing** converts a wrapper into a primitive.
- **Widening** happens automatically for allowed conversions.
- **Narrowing** may lose information and often needs a cast.

### Small coding practice

Try writing this yourself.

```java
public class Main {
    public static void main(String[] args) {
        int a = 50;
        Integer b = a;
        int c = b;

        double d = c;
        int e = (int) 45.75;

        System.out.println(b);
        System.out.println(c);
        System.out.println(d);
        System.out.println(e);
    }
}
```

Expected output

```text
50
50
50.0
45
```

**Your interview practice** — Try explaining each conversion in this program aloud. If you can explain why each line works, you've understood the main ideas of this page.
