# Volatile Keyword in Java

Volatile keyword is Used for variables that can be modified by multiple threads simultaneously. 
It ensures that the most up-to-date value is always used.

The volatile keyword in Java is used primarily in multithreading to ensure that changes to a 
variable are visible to all threads. 
It guarantees that when one thread modifies the value of a volatile variable, 
the updated value is immediately visible to all other threads.

However, the volatile keyword has specific usage rules, and it cannot be applied 
to methods or classes directly.
~~~
volatile boolean flag = false;
~~~

**Summary**
-	The volatile keyword ensures that changes to a variable are visible to all threads.
-	It is only applicable to variables, not methods, classes, or blocks.
-	Use volatile when you need visibility across threads for simple variables, such as flags or state indicators.
-	Combine volatile with synchronized or atomic variables when you need atomicity for compound operations.
-	It is not a substitute for synchronization in complex multithreaded applications.


## 1. What is the `volatile` keyword in Java?

The `volatile` keyword is used with the variables that are shared between multiple threads.

When one thread changes a volatile variable, other threads reading that variable can see the updated value.

```java
class Task {
    volatile boolean flag = false;
}
```

Here, if one thread changes `flag` to `true`, another thread reading it will see the updated value.

### Cross question — Why do we need `volatile`?

When multiple threads use the same variable, one thread may change its value while another thread is still using an old value.

We use `volatile` to make sure changes to that variable are visible to other threads when they read it.

### Cross question — Does `volatile` always read directly from main memory?

That is a common way to explain it in interviews, but the actual rule is about visibility.

Java guarantees that a read of a volatile variable sees the latest write according to its memory rules. How the processor achieves this can vary.

---

## 2. What are the main properties of `volatile`?

- It makes changes to a variable visible to other threads reading it.
- It can be used with instance variables and static variables.
- Reading or writing one volatile variable is atomic.
- It does not make operations like `count++` atomic.
- It does not lock the variable.

### Cross question — What does atomic mean?

Atomicity: The volatile keyword guarantees that reads and writes to a volatile variable are atomic (i.e., the operations are completed entirely or not at all). 
However, only writes and reads of single variables are atomic. Operations like increment (i++) are not atomic even on volatile variables.

An atomic operation happens as one complete operation.
For example, reading a volatile `int` or writing a value to it is atomic.


---

## 3. Can we use `volatile` with methods, classes or blocks?

No. We can use `volatile` only with fields of a class.
We will get  Compilation error if we use with it class or methods.
Java also does not allow volatile blocks or volatile local variables.

```java
class Demo {
    volatile int count = 10;
}
```

---

## 4. Can we overload or override a volatile method?

No. Java does not allow us to declare a method as volatile.
We can declare a field as volatile and use that field inside a method.

---

## 5. Can we make a class, interface or abstract class volatile?

No. We can not declare a class, interface or abstract class as volatile.

However, a class or abstract class can contain volatile variables.

```java
abstract class Task {
    volatile boolean running = true;
}
```

Here, the variable `running` is volatile.

### Cross question — Can a child class inherit a volatile variable?

Yes. A child class can inherit a volatile field if the field is accessible to it.

```java
class Parent {
    protected volatile boolean running = true;
}

class Child extends Parent {
    void stop() {
        running = false;
    }
}
```

---

## 6. When should we use `volatile`?

We use `volatile` when multiple threads need to see changes made to the same variable.

One common example is using a flag to stop a thread.

```java
class Task {
    volatile boolean running = true;

    void stopTask() {
        running = false;
    }
}
```

Here, one thread can call `stopTask()`.

Another thread checking `running` can see that it has changed to `false` and stop its work.

---

## 7. Is `volatile` thread safe?

No, a volatile variable in Java is not fully thread-safe on its own. It guarantees visibility and prevents instruction reordering across threads, but it does not guarantee atomicity
`volatile` makes reads and writes to a variable visible across threads.


```java
class Counter {
    volatile int count = 0;

    void increase() {
        count++;
    }
}
```

If two threads call `increase()` at the same time, we may get an incorrect count.

### Cross question — Why is `count++` not atomic?

Because `count++` works in three steps.

1. Read the current value.
2. Increase the value by one.
3. Write the new value.

For example, suppose `count` is `5`.

- Thread 1 reads `5`.
- Thread 2 also reads `5`.
- Thread 1 writes `6`.
- Thread 2 also writes `6`.

The expected value is `7`, but the result is `6`.

This can happen even when `count` is volatile.

---

## 8. What should we use when `volatile` is not enough?

When multiple threads need to increase the same value safely, we can use `synchronized` or a class such as `AtomicInteger`.

```java
class Counter {
    private int count = 0;

    public synchronized void increase() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }
}
```

Here, only one thread at a time can hold the lock on the same Counter object.

This allows each call to `increase()` to finish updating the count safely.

### Cross question — What is the difference between `volatile` and `synchronized`?

`volatile` makes changes to a variable visible to other threads.

`synchronized` uses a lock. Only one thread at a time can hold that lock, and it also helps make changes visible to threads using the same lock.

We can use `synchronized` when several steps need to happen together safely.

---

## 9. Can we use `volatile` and `static` together?

Yes. We can use both keywords together.

`static` means the variable belongs to the class.

`volatile` means changes to the variable are visible to other threads reading it.

```java
class Task {
    static volatile boolean running = true;
}
```

Here, all objects share the same `running` variable, and threads reading it can see its updated value.

---

## 10. Can we use `volatile` and `final` together?

No. Java does not allow a field to be both `volatile` and `final`.

`final` means the variable can be assigned only once.

`volatile` is useful when we want other threads to see changes to a variable.

```java
class Demo {
    // final volatile int count = 10; // Compilation error
}
```

---

## 11. Can we use `volatile` and `transient` together?

Yes. We can use both keywords together.

`volatile` makes changes visible to other threads.

`transient` tells Java to skip the field during default object serialization.

```java
class Counter implements java.io.Serializable {
    transient volatile int count = 0;
}
```

Here, threads can see changes to `count`, but Java skips it when saving the object using default serialization.

---

## 12. Can we use `volatile` and `synchronized` together?

Yes. We can use both together.

```java
class Counter {
    private volatile int count = 0;

    public synchronized void increase() {
        count++;
    }

    public int getCount() {
        return count;
    }
}
```

Here, `synchronized` makes sure only one thread at a time can run `increase()` on the same object.

`volatile` lets `getCount()` read the updated value without taking the lock.

### Cross question — Do we always need `volatile` with `synchronized`?

No. If all reads and writes use the same lock, `synchronized` already provides visibility.

In the previous example, we use `volatile` because `getCount()` reads the value without taking that lock.

---

## 13. Can we use `volatile` with an object?

Yes. We can declare an object reference as volatile.

```java
class Student {
    String name;
}

class Demo {
    volatile Student student = new Student();
}
```

Here, `student` is a volatile reference.

When one thread assigns a new object to `student`, other threads reading the reference can see the new object.

### Cross question — Does `volatile` make every field of the object thread safe?

No. If we change `student.name` later, that change needs its own visibility and thread safety rules.

We can use synchronization or other suitable methods to handle shared changes to the object's data.

---

## 14. Can we use `volatile` with arrays?

Yes. We can declare an array reference as volatile.

```java
class Demo {
    volatile int[] numbers = {10, 20, 30};
}
```

Here, `numbers` is volatile.

### Cross question — Are all the elements of the array volatile?

No. Only the array reference is volatile.

```java
numbers = new int[] {40, 50}; // Changes the reference
numbers[0] = 100;             // Changes an element
```

Changing the reference has volatile visibility rules.

Changing an element does not automatically make that element volatile.

---

## 15. Can we use `volatile` with collections?

Yes. We can declare a collection reference as volatile.

```java
class Demo {
    volatile java.util.ArrayList<String> names =
        new java.util.ArrayList<>();
}
```

Here, `names` is a volatile reference.

### Cross question — Does `volatile` make an `ArrayList` thread safe?

No. It makes changes to the `names` reference visible.

If multiple threads add or remove items from the same list, we still need a thread safe way to manage those changes.

---

## 16. When should we avoid using only `volatile`?

We should avoid using only `volatile` when an operation needs several steps to happen safely.

For example,

```java
count++;
balance = balance - amount;
```

Both operations read a value, change it and write it back.

If multiple threads perform these operations on the same data, we may need `synchronized` or an atomic class.

---

## 17. Can we declare a local variable as volatile?

No. Java does not allow `volatile` with local variables.

```java
class Demo {
    void show() {
        // volatile int count = 10; // Compilation error
    }
}
```

We use `volatile` with fields of a class.

---

## 18. What is the difference between `volatile` and `final`?

`volatile` is used when changes to a field need to be visible to other threads.

`final` means a variable can be assigned only once.

```java
class Demo {
    volatile int count = 0;
    final int max = 100;
}
```

Here, `count` can change, and other threads reading it can see the updated value.

The value of `max` cannot be reassigned.

---

# Small Coding Practice

Try writing this program yourself.

```java
class Task {
    volatile boolean running = true;

    void stopTask() {
        running = false;
    }
}

public class Main {
    public static void main(String[] args)
            throws InterruptedException {

        Task task = new Task();

        Thread worker = new Thread(() -> {
            while (task.running) {
                // Doing some work
            }

            System.out.println("Worker stopped");
        });

        worker.start();

        Thread.sleep(1000);
        task.stopTask();

        worker.join();
    }
}
```

**Output**

```text
Worker stopped
```

### How does this program work?

1. We create a Task object with `running` set to `true`.
2. The worker thread starts and checks `running`.
3. The main thread waits for about one second.
4. The main thread calls `stopTask()` and changes `running` to `false`.
5. The worker sees the updated value and exits the loop.
6. The worker prints `Worker stopped`.

### Why did we use `volatile` here?

The main thread changes `running`, and the worker thread reads it.

We use `volatile` so the worker can see the change and stop its loop.

---

# Quick Interview Revision

| Question | Answer |
|---|---|
| What is `volatile`? | It makes changes to a field visible to other threads reading it. |
| Can we use it with static variables? | Yes. |
| Can we use it with methods? | No. |
| Can we use it with classes? | No. |
| Can we use it with final? | No. |
| Can we use it with transient? | Yes. |
| Is `count++` atomic with volatile? | No. |
| Can we use it with arrays? | Yes, but it applies to the array reference. |
| Does volatile lock a variable? | No. |
| When do we use it? | When threads need to see changes to a shared field, such as a stop flag. |

**The most important answer to remember for interviews**

The `volatile` keyword is used when multiple threads share a variable. It makes changes made by one thread visible to other threads reading that variable. But it does not make operations like `count++` atomic. For those operations, we can use `synchronized` or atomic classes.
