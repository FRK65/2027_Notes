# Java Page 2 — Classes, Objects and Main Method

## Q1. What is a class in Java?

A class is a blueprint or template that defines the structure and behavior of objects. 
It defines the fields (data) and methods (behaviour) that its objects can have.

```java
class Car {
    String color;

    void start() {
        System.out.println("Car started");
    }
}
```

## Q2. What is an object in Java?

An object is an instance of a class. It has its own identity and can hold values in its fields.

```java
Car car1 = new Car();
```

Here, `new Car()` creates an object, and `car1` stores a reference to it.

## Q3. What is the state of an object?

The state of an object refers to the current values of its fields (data members). 

```java
car1.color = "Red";
```
Here, `"Red"` is the current value of the car's `color` field.

## Q4. What is the behaviour of an object?

The behaviour of an object refers to the actions it can perform through its methods.

```java
car1.start();
```

Here, `start()` represents the behaviour of the car.

## Q5. What is the main method in Java?

The main method is the entry point of any Java application. The Java Virtual Machine (JVM) 
calls this method when you run the program.

If you change the main method name to something other than main, such as main1, 
the Java runtime will not recognize it as the entry point. 
The main method must always be named main for the JVM to start execution. 
If you change to something else then In this case, you'll get a runtime error: "No main method found in class HelloWorld"

And If there is no main method, then the class cannot be executed from the command line or any Java runtime environment. 
You will get an error message from the Java runtime like this:
"Error: Main method not found in class HelloWorld, please define the main method as: 
public static void main(String[] args)."

The traditional main method looks like this.

```java
public static void main(String[] args) {
    System.out.println("Hello, World!");
}
```

## Q6. What is `public` in Java?

`public` is an access modifier that controls the visibility of classes, methods, constructors and fields.
 A public method can be accessed from other classes when its DecLaring class is accessible.

-   This is an access modifier that specifies the visibility of the class, method, or field. 
    When used with the main method, it means the method is accessible from anywhere.
-   It makes the class or method accessible to all other classes and packages.
-   If you make the main method private, Java will still compile the code. 
    However, when running the program, the Java runtime will not be able to access 
    the main method, as it's private. 
You will get a runtime error: **No main method found in class HelloWorld.**

### Why is `public` used in the main method?

In the traditional main method, `public` makes the method accessible to the Java launcher.

```java
public static void main(String[] args) {
    System.out.println("Hello");
}
```

### What happens if we remove `public` from the main method?

The code can compile. On older Java versions, the launcher will report that it cannot find a suitable main method.

Java 25 and later also allow eligible main methods with package or protected access.

## Q7. What is `static` in Java?

- If static keyword is used with method and fields then it indicates that the method or field Belongs To the Class, 
Rather than the object of the class. 
-   The main method is static Because it is invoked by the JVM when the program starts, 
 without creating an object of the class.
-	static methods can be called without creating an instance of the class.
-	If you remove the static keyword from the main method, the method will no longer be 
recognized as the entry point by the Java runtime. 
- This will result in the following error at runtime:
No main method found in class HelloWorld

`static` is a keyword used for class members (fields and methods). 
A static method belongs to the class and can be called without creating an object of that class.

```java
class Demo {
    static void show() {
        System.out.println("Hello");
    }
}
```

We can call it using `Demo.show()`.

### What happens if we remove `static` from the main method?

On older Java versions, the code can compile, but the instance method cannot serve as the traditional entry point.

Java 25 and later support eligible instance main methods. The runtime can create an object and invoke its `main` method.

## Q8. What is `void` in Java?

`void` indicates that a method does not return a value to its caller.
Here This is the return type of the main method. void means that the method does not 
return any value.

```java
void greet() {
    System.out.println("Hello");
}
```

### Why is `void` used in the main method?

The main method does not return a value. It can perform operations, print output and call other methods.

### Can the main method return an `int`?

A method named `main` can return an `int` as an ordinary Java method. But It cannot serve as the application entry point with that return type. An eligible main method returns `void`.

## Q9. What is `String[] args` in Java?

`String[] args` is a parameter that receives command line arguments as an array of strings.

- `String` represents data type.
- `[]` indicates an array.
- `args` is the parameter name.

Example: If you run java HelloWorld arg1 arg2, then args[0] will contain "arg1" and args[1] will 
contain "arg2".

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println(args[0]);
    }
}
```

Run it using

```text
java HelloWorld Rahul
```

Output

```text
Rahul
```

### Can we use the main method without using `args`?

Yes. We can leave the parameter unused.
If you provide the args parameter but do not use it in the method body, 
the program will still compile and run correctly.
The args parameter is optional for the functionality of the program. 
You can ignore it or leave it unused without any issue. 

```java
public static void main(String[] args) {
    System.out.println("Hello");
}
```

### Can we remove `String[] args` completely?

The traditional main method requires the `String[]` parameter. Java 25 and later also support an eligible no-argument main method.

```java
void main() {
    System.out.println("Hello");
}
```
for Traditional Error: Main method not found in class HelloWorld, please define the main method as:
   public static void main(String[] args)
for 25 and later : it will work

### Can we change the name `args`?

Yes. `args` is an ordinary parameter name.

```java
public static void main(String[] names) {
    System.out.println(names[0]);
}
```

## 11. What is varargs (Variable Arguments) in Java?

Varargs (Variable Arguments) allows a method to accept a variable number of arguments. It uses three dots (`...`).

### Can we use `String... args` in the main method?

Yes. Both forms work for the traditional main method.

```java
public static void main(String... args) {
    System.out.println("Hello");
}
```

Inside the method, `args` is a `String` array.

## 12. Can the main class be abstract?

Yes. An abstract class can contain a static main method.

```java
public abstract class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

This works because the static main method can be invoked without creating an object of the abstract class.

### Can we create an object of an abstract class?

We cannot directly create an instance of an abstract class using `new` with that abstract class name alone.

## 13. Can the main class be final?

Yes. A final class cannot be extended by another class. It can contain a main method.

```java
public final class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

### Does `final` prevent the main method from running?

No. `final` prevents inheritance from the class. The static main method can still run normally.

## 14. Can a Java class exist without a main method?

Yes. A class can compile and be used by other classes without having a main method.

If we try to launch it directly and it has no eligible entry point, the Java launcher reports an error.

---
