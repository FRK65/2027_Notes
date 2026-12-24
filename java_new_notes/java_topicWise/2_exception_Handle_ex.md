# Exception Handling in Java

I've checked your notes and corrected the concepts where needed. These answers are written in simple language so you can explain them directly in an interview.

## Part 1 — Exception Basics

### 1. What is an exception in Java?

An exception is an event that interrupts the normal flow of a program while it is running.

For example, dividing an integer by zero or trying to open a missing file can cause an exception.

```java
int a = 10;
int b = 0;
System.out.println(a / b); // ArithmeticException
```

### 2. What is exception handling in Java?

Exception handling is a way to handle problems that happen while a program is running.

It helps us decide what the program should do when something goes wrong.

```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Cannot divide by zero");
}

System.out.println("Program continues");
```

**Output**

```text
Cannot divide by zero
Program continues
```

### 3. Why do we use exception handling?

We use exception handling to deal with problems in a controlled way.

For example, if a user enters an invalid number, we can show a message and ask them to try again.

### 4. What is the exception hierarchy in Java?

`Throwable` is the parent class of both `Exception` and `Error`.

```text
Throwable
├── Error
│   ├── OutOfMemoryError
│   └── StackOverflowError
└── Exception
    ├── IOException
    ├── SQLException
    └── RuntimeException
        ├── NullPointerException
        └── ArithmeticException
```

### 5. What is an Error in Java?

An Error usually means a serious problem that the application cannot easily recover from.

For example, `StackOverflowError` can happen when a method calls itself too many times.

### Cross question — What is the difference between Exception and Error?

An Exception represents a problem the program may be able to handle.

An Error usually represents a serious problem with the JVM or its resources.

Both extend `Throwable`.

---

## Part 2 — Checked and Unchecked Exceptions

### 6. What is a checked exception?

A checked exception is an exception that the compiler makes us catch or declare using `throws`.

Examples include `IOException`, `SQLException` and `ClassNotFoundException`.

```java
void readFile() throws java.io.IOException {
    java.nio.file.Files.readString(
        java.nio.file.Path.of("notes.txt")
    );
}
```

### 7. What is an unchecked exception?

An unchecked exception does not have to be caught or declared by the programmer.

It often happens because of a mistake in the code.

Examples include `NullPointerException`, `ArithmeticException` and `IllegalArgumentException`.

```java
String name = null;
System.out.println(name.length()); // NullPointerException
```

### 8. What is the difference between checked and unchecked exceptions?

| Checked exception | Unchecked exception |
|---|---|
| Compiler checks whether we catch or declare it | Compiler does not require us to catch or declare it |
| Example `IOException` | Example `NullPointerException` |
| Often represents an I/O or other external problem | Often represents a programming mistake |

### Cross question — Do checked exceptions happen at compile time?

No. They happen at runtime too.

The compiler checks at compile time whether our code catches or declares them.

### 9. What is `NullPointerException`?

It happens when we try to use an object reference that is `null`.

```java
String name = null;
// name.length(); // NullPointerException
```

### 10. What is `ArrayIndexOutOfBoundsException`?

It happens when we try to access an array using an index outside its range.

```java
int[] numbers = {10, 20};
// System.out.println(numbers[2]);
```

The valid indexes are `0` and `1`.

### 11. What is `ArithmeticException`?

It can happen when an integer is divided by zero.

```java
int divisor = 0;
// int result = 10 / divisor; // ArithmeticException
```

### Cross question — Does dividing a double by zero throw the same exception?

No. Floating point division can produce values such as infinity or `NaN`.

```java
System.out.println(10.0 / 0.0); // Infinity
```

---

## Part 3 — Exception Keywords

### 12. What are the five exception handling keywords?

- `try` — contains code that may throw an exception.
- `catch` — handles a matching exception.
- `finally` — runs cleanup code when execution leaves the try or catch block in normal circumstances.
- `throw` — throws an exception.
- `throws` — declares exceptions that a method may pass to its caller.

### 13. What is `try` in Java?

We use `try` to put code that may throw an exception.

```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Error");
}
```

### Cross question — Can we use `try` without `catch`?

Yes, if we use `finally` with it. A try-with-resources statement can also stand alone.

```java
try {
    System.out.println("Working");
} finally {
    System.out.println("Finished");
}
```

### 14. What is `catch` in Java?

The `catch` block handles an exception thrown from the related `try` block.

```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Division failed");
}
```

### Cross question — Can we use `catch` without `try`?

No. A catch block must belong to a try statement.

### 15. Can we use multiple catch blocks?

Yes. We can use multiple catch blocks to handle different exceptions.

```java
try {
    int number = Integer.parseInt("abc");
    System.out.println(10 / number);
} catch (NumberFormatException e) {
    System.out.println("Invalid number");
} catch (ArithmeticException e) {
    System.out.println("Division by zero");
}
```

### Cross question — Which catch block should come first?

The more specific exception should come before its parent exception.

```java
try {
    int number = Integer.parseInt("abc");
} catch (NumberFormatException e) {
    System.out.println("Invalid number");
} catch (Exception e) {
    System.out.println("Other exception");
}
```

If we put `Exception` first, the later `NumberFormatException` catch becomes unreachable and compilation fails.

### 16. What is `finally` in Java?

The `finally` block is used for code that should run when we leave a try or catch block.

It usually runs whether an exception occurs or not.

```java
try {
    System.out.println("Try");
} catch (Exception e) {
    System.out.println("Catch");
} finally {
    System.out.println("Finally");
}
```

**Output**

```text
Try
Finally
```

### Cross question — Does `finally` always run?

Usually, yes. It may not run if the JVM stops before it gets there, for example through `System.exit()`.

### Cross question — Does `finally` run if we return from `try`?

Yes, normally.

```java
static int test() {
    try {
        return 10;
    } finally {
        System.out.println("Finally runs");
    }
}
```

The finally block runs before the method returns `10`.

### 17. What is the difference between `try-catch` and `try-finally`?

`try-catch` lets us handle a matching exception.

`try-finally` lets us run cleanup code as we leave the block. The exception can still move to the caller.

---

## Part 4 — `throw` and `throws`

### 18. What is `throw` in Java?

We use `throw` to raise an exception ourselves.

```java
static void checkAge(int age) {
    if (age < 18) {
        throw new IllegalArgumentException("Age must be 18 or above");
    }
}
```

### 19. What is `throws` in Java?

We use `throws` in a method declaration to tell the caller which exceptions the method may pass to it.

```java
void readFile() throws java.io.IOException {
    java.nio.file.Files.readString(
        java.nio.file.Path.of("notes.txt")
    );
}
```

### 20. What is the difference between `throw` and `throws`?

| `throw` | `throws` |
|---|---|
| Raises an exception | Declares possible exceptions |
| Used inside code | Used in a method or constructor declaration |
| Throws one exception object at a time | Can list multiple exception types |

### 21. Can a method declare multiple exceptions?

Yes. We separate the exception types with commas.

```java
void process() throws java.io.IOException,
                      java.sql.SQLException {
    // Processing code
}
```

### Cross question — Does `throws` actually throw an exception?

No. It declares that the method may pass an exception to its caller.

The exception must still occur or be thrown during execution.

---

## Part 5 — Custom Exceptions

### 22. What is a custom exception?

A custom exception is an exception we create for a specific problem in our application.

For example, a banking application can use `InsufficientFundsException` when a withdrawal is greater than the balance.

### 23. How do we create a custom checked exception?

We extend the `Exception` class.

```java
class InvalidAccountException extends Exception {
    InvalidAccountException(String message) {
        super(message);
    }
}
```

We can use it like this.

```java
static void checkAccount(boolean valid)
        throws InvalidAccountException {

    if (!valid) {
        throw new InvalidAccountException("Invalid account");
    }
}
```

The caller must catch the exception or declare it.

### 24. How do we create a custom unchecked exception?

We extend `RuntimeException`.

```java
class InsufficientFundsException extends RuntimeException {
    InsufficientFundsException(String message) {
        super(message);
    }
}
```

```java
static void withdraw(int amount, int balance) {
    if (amount > balance) {
        throw new InsufficientFundsException("Not enough balance");
    }
}
```

The compiler does not require the caller to catch or declare it.

### Cross question — Why do we use `super(message)`?

It passes the message to the parent exception class.

We can read that message using `getMessage()`.

---

## Part 6 — Other Important Interview Questions

### 25. What happens if we do not catch an exception?

Java looks for a matching catch block in the calling methods.

If no handler is found, the thread ends. The default uncaught exception handler normally prints the stack trace.

### 26. What is stack unwinding?

Stack unwinding happens when Java leaves method calls while looking for a catch block that can handle an exception.

For example, if `methodC()` throws an exception, Java may look in `methodB()` and then `methodA()` for a matching catch.

### 27. Can we catch `Throwable`?

Yes. We can write `catch (Throwable t)`.

It catches both Exceptions and Errors. In ordinary application code, we usually catch the specific exceptions we can handle.

### 28. What is `ExceptionInInitializerError`?

It can happen when a class fails during static initialization because an exception was thrown.

```java
class Demo {
    static int value = initialize();

    static int initialize() {
        throw new RuntimeException("Initialization failed");
    }
}
```

### 29. What is `NoClassDefFoundError`?

It can happen when the JVM needs a class definition that it cannot find or use.

For example, a class may have been available during compilation but missing at runtime.

### 30. What is the difference between `ClassNotFoundException` and `NoClassDefFoundError`?

`ClassNotFoundException` is a checked exception that can occur when code explicitly asks to load a class by name and it cannot be found.

`NoClassDefFoundError` is an Error that can occur when the JVM needs a class definition and cannot use it.

### 31. What is the difference between `final`, `finally` and `finalize()`?

| Keyword or method | Simple answer |
|---|---|
| `final` | Limits reassignment, overriding or inheritance. |
| `finally` | Runs cleanup code when leaving a try statement in normal circumstances. |
| `finalize()` | An old cleanup method, deprecated for removal. Its execution is not guaranteed. |

### 32. What is try-with-resources?

It is a way to close resources automatically when the try block finishes.

For example, we can use it to close a file reader.

```java
try (java.io.BufferedReader reader =
        java.nio.file.Files.newBufferedReader(
            java.nio.file.Path.of("notes.txt"))) {

    System.out.println(reader.readLine());

} catch (java.io.IOException e) {
    System.out.println("Could not read file");
}
```

### 33. Can we handle multiple exceptions in one catch block?

Yes, when we want to handle different exception types in the same way.

```java
try {
    int number = Integer.parseInt("abc");
    System.out.println(10 / number);
} catch (NumberFormatException | ArithmeticException e) {
    System.out.println("Invalid calculation");
}
```

This is called multi-catch.

---

# Quick Interview Revision

| Question | Simple answer |
|---|---|
| What is an exception? | Something that interrupts normal program execution. |
| What is exception handling? | Handling problems that happen during execution. |
| What is Throwable? | The parent of Exception and Error. |
| What is a checked exception? | We must catch it or declare it. |
| What is an unchecked exception? | The compiler does not require us to catch or declare it. |
| What is `try`? | The block containing code that may throw an exception. |
| What is `catch`? | The block that handles a matching exception. |
| What is `finally`? | A block commonly used for cleanup. |
| What is `throw`? | Raises an exception. |
| What is `throws`? | Declares possible exceptions. |
| What is a custom exception? | An exception we create for our application. |
| Can we use multiple catch blocks? | Yes. Put specific exceptions first. |
| Can finally run after return? | Normally, yes. |
| Can we catch Throwable? | Yes, though ordinary application code usually catches specific exceptions. |
| What is stack unwinding? | Leaving method calls while looking for a matching handler. |
| What is try-with-resources? | It automatically closes resources when the block ends. |

**Your notes now cover 33 main interview questions**, including checked and unchecked exceptions, all five keywords, custom exceptions, common errors and resource cleanup.

One correction to remember from your original notes is that an uncaught exception normally ends the affected thread. Other threads may continue running.
