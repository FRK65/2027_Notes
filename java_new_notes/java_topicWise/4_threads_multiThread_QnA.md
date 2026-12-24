# Threads and Multithreading in Java

I've checked your notes and corrected the concepts where needed. The answers use simple language so you can remember them and explain them directly in an interview.

# Part 1 — Thread Basics

## 1. What is a Thread in Java?

A thread is a path of execution inside a program.

A Java program can have multiple threads doing different tasks at the same time.

For example, a music player can use one thread to play music and another to respond to button clicks.

## 2. Why do we need Threads?

We use threads to run multiple tasks concurrently.

They can help a program stay responsive while another task is running. They can also improve performance when tasks can run in parallel.

For example, while a file is downloading, the user can continue using the application.

### Cross question — Do multiple threads always improve performance?

No. Creating and managing threads takes time and memory.

Performance depends on the tasks, available CPU resources and how the threads share data.

## 3. What is the difference between a Process and a Thread?

A process is a running program. A thread is a path of execution inside that process.

| Process | Thread |
|---|---|
| Has its own memory space | Shares the process's memory with other threads |
| Can contain multiple threads | Performs a part of the program's work |
| Usually takes more resources to create | Usually takes fewer resources to create |

For example, a running Java application is a process, and its main thread executes the `main()` method.

## 4. What is Multithreading in Java?

Multithreading means using multiple threads in one program to perform tasks concurrently.

For example, one thread can download a file while another updates the screen.

### Cross question — What is the difference between concurrency and parallelism?

**Concurrency** means multiple tasks make progress during the same period.

**Parallelism** means multiple tasks actually run at the same time, usually on different CPU cores.

---

# Part 2 — Creating Threads

## 5. How can we create a Thread in Java?

Two common ways for beginners are

1. Extending the `Thread` class.
2. Implementing the `Runnable` interface and passing the task to a `Thread`.

We can also use an executor service to manage threads and tasks.

## 6. How do we create a Thread by extending the Thread class?

We extend the `Thread` class, override `run()` and call `start()` on the object.

```java
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Thread is running");
    }
}

public class Main {
    public static void main(String[] args) {
        MyThread t1 = new MyThread();
        t1.start();
    }
}
```

**Output**

```text
Thread is running
```

Here, `start()` starts a new thread, and that thread executes `run()`.

### Cross question — Why is extending Thread less flexible?

Java allows a class to extend only one class.

If our class already extends another class, it cannot also extend `Thread`.

## 7. How do we create a Thread using Runnable?

We implement the `Runnable` interface and write the task inside `run()`.

Then we pass the Runnable object to a Thread and call `start()`.

```java
class MyTask implements Runnable {
    @Override
    public void run() {
        System.out.println("Task is running");
    }
}

public class Main {
    public static void main(String[] args) {
        MyTask task = new MyTask();

        Thread t1 = new Thread(task);
        t1.start();
    }
}
```

**Output**

```text
Task is running
```

Here, `MyTask` contains the work and `Thread` runs that work.

### Cross question — Which is better, Thread or Runnable?

We usually prefer `Runnable` when we only need to define a task.

Our class can still extend another class, and we can pass the same task to different threads if it is safe to do so.

## 8. Can we create a Thread using a lambda expression?

Yes. `Runnable` has one abstract method, `run()`, so we can use a lambda.

```java
public class Main {
    public static void main(String[] args) {
        Thread t1 = new Thread(() -> {
            System.out.println("Thread is running");
        });

        t1.start();
    }
}
```

This is useful when the task is small.

---

# Part 3 — Thread Methods

## 9. What is `start()` in Java?

`start()` starts a new thread of execution.

The new thread then executes its `run()` method.

```java
Thread t1 = new Thread(() -> System.out.println("Hello"));
t1.start();
```

## 10. What is `run()` in Java?

`run()` contains the work that the thread should perform.

If we call `run()` directly, the current thread executes the method like a normal method call.

```java
Thread t1 = new Thread(() -> System.out.println("Hello"));

t1.run();   // Runs on the current thread
t1.start(); // Starts a new thread
```

## 11. What is the difference between `start()` and `run()`?

| `start()` | `run()` |
|---|---|
| Starts a new thread | Contains or runs the task |
| The new thread executes `run()` | A direct call runs on the current thread |
| Can be called once per Thread object | Can be called directly like a normal method |

### Cross question — What happens if we call `start()` twice?

Java throws `IllegalThreadStateException`.

A Thread object can be started only once, even if it has already finished.

```java
Thread t1 = new Thread(() -> System.out.println("Hello"));

t1.start();
// t1.start(); // IllegalThreadStateException
```

## 12. What is `Thread.sleep()`?

`Thread.sleep()` pauses the current thread for a specified amount of time.

```java
Thread.sleep(1000);
```

This pauses the current thread for about one second.

### Cross question — Can `sleep()` throw an exception?

Yes. It can throw `InterruptedException` if the thread is interrupted while sleeping.

```java
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
```

### Cross question — Does `sleep()` release a lock?

No. A thread keeps any synchronized locks it holds while sleeping.

## 13. What is `isAlive()`?

`isAlive()` checks whether a thread has started and has not finished yet.

```java
Thread t1 = new Thread(() -> System.out.println("Hello"));

System.out.println(t1.isAlive()); // false

t1.start();
```

After the thread finishes, `isAlive()` returns `false`.

## 14. What are `getName()` and `setName()`?

`getName()` returns the name of a thread.

`setName()` changes the name of a thread.

```java
Thread t1 = new Thread();

t1.setName("DownloadThread");

System.out.println(t1.getName());
```

**Output**

```text
DownloadThread
```

## 15. What is `getId()`?

`getId()` returns the ID of a thread.

It is deprecated in newer Java versions. From Java 19, we can use `threadId()`.

```java
Thread t1 = new Thread();

System.out.println(t1.threadId()); // Java 19+
```

## 16. What is Thread Priority?

Thread priority is a value that can help the scheduler decide how to schedule a platform thread.

Java provides these constants.

| Constant | Value |
|---|---|
| `Thread.MIN_PRIORITY` | 1 |
| `Thread.NORM_PRIORITY` | 5 |
| `Thread.MAX_PRIORITY` | 10 |

```java
Thread t1 = new Thread();

t1.setPriority(Thread.MAX_PRIORITY);

System.out.println(t1.getPriority());
```

### Cross question — Does a high-priority thread always run first?

No. The scheduler decides when each thread runs.

Priority does not guarantee the execution order. Virtual threads have a fixed priority of 5.

## 17. What is `join()` in Java?

`join()` makes the current thread wait for another thread to finish.

```java
public class Main {
    public static void main(String[] args)
            throws InterruptedException {

        Thread t1 = new Thread(() -> {
            System.out.println("Task finished");
        });

        t1.start();
        t1.join();

        System.out.println("Main finished");
    }
}
```

**Output**

```text
Task finished
Main finished
```

Here, the main thread waits for `t1` to finish before printing `Main finished`.

## 18. What is `Thread.currentThread()`?

It returns the Thread object for the thread that is currently running the code.

```java
System.out.println(Thread.currentThread().getName());
```

When called inside `main()`, it commonly prints `main`.

---

# Part 4 — Daemon Threads

## 19. What is a Daemon Thread?

A daemon thread is a background thread that does not keep the JVM running by itself.

When all non-daemon threads have finished, the JVM can exit even if daemon threads are still running.

## 20. What is a User Thread?

A user thread is a non-daemon thread.

The JVM normally stays running while at least one user thread is alive.

| User thread | Daemon thread |
|---|---|
| Keeps the JVM running while alive | Does not keep the JVM running by itself |
| Used for application work that must finish | Often used for background work |

## 21. How do we make a thread a Daemon Thread?

We call `setDaemon(true)` before starting a platform thread.

```java
Thread t1 = new Thread(() -> {
    System.out.println("Background task");
});

t1.setDaemon(true);
t1.start();
```

### Cross question — What happens if we call `setDaemon()` after `start()`?

Java throws `IllegalThreadStateException` if the thread is already alive.

### Cross question — Are all threads user threads by default?

A new platform thread normally inherits the daemon status of the thread that creates it.

A thread created by the main thread is usually a user thread. Virtual threads are always daemon threads.

---

# Part 5 — Thread Lifecycle

## 22. What are the states of a Thread in Java?

Java has six thread states.

| State | Simple meaning |
|---|---|
| `NEW` | The thread is created but has not started. |
| `RUNNABLE` | The thread is running or ready to run. |
| `BLOCKED` | The thread is waiting to enter a synchronized section because another thread holds its monitor. |
| `WAITING` | The thread is waiting for another thread to perform an action, without a time limit. |
| `TIMED_WAITING` | The thread is waiting for a specified amount of time. |
| `TERMINATED` | The thread has finished execution. |

## 23. What is the NEW state?

A thread is in the NEW state when we create its object but have not called `start()`.

```java
Thread t1 = new Thread();

System.out.println(t1.getState());
```

**Output**

```text
NEW
```

## 24. What is the RUNNABLE state?

After we call `start()`, the thread can become RUNNABLE.

It may be running or waiting for CPU time.

```java
t1.start();
```

The scheduler decides when it gets CPU time.

## 25. What is the BLOCKED state?

A thread is BLOCKED when it is waiting to enter a synchronized block or method whose monitor is held by another thread.

```java
synchronized (lock) {
    // Shared work
}
```

If another thread holds `lock`, the thread trying to enter this block may become BLOCKED.

## 26. What is the WAITING state?

A thread is WAITING when it waits without a time limit for another thread to perform an action.

Examples include

- `object.wait()`
- `thread.join()` when waiting for a live thread to finish

## 27. What is the TIMED_WAITING state?

A thread is TIMED_WAITING when it waits for a specified amount of time.

Examples include

```java
Thread.sleep(1000);
```

Other examples are `wait(1000)` and `join(1000)` when they cause the thread to wait.

## 28. What is the TERMINATED state?

A thread is TERMINATED when its `run()` method finishes or exits because of an uncaught exception.

We cannot restart that Thread object.

### Cross question — Is `sleep()` WAITING or TIMED_WAITING?

`Thread.sleep()` puts the current thread in TIMED_WAITING while it sleeps.

### Cross question — Does `Thread.yield()` put a thread in TIMED_WAITING?

No. It gives the scheduler a hint that the current thread is willing to give up CPU time. It may remain RUNNABLE.

### Cross question — Is I/O waiting a separate Java thread state?

No. Java has only six official `Thread.State` values. A thread waiting for I/O may appear in different states depending on the operation and JVM.

---

# Part 6 — Synchronization and Shared Data

## 29. What is Thread Synchronization?

Synchronization helps us control how threads access shared data.

We can use `synchronized` to make sure only one thread at a time holds the same lock.

```java
class Counter {
    private int count = 0;

    synchronized void increase() {
        count++;
    }

    synchronized int getCount() {
        return count;
    }
}
```

Here, two threads using the same Counter object cannot run these synchronized methods at the same time.

## 30. Why do we need Synchronization?

When multiple threads change the same data, the result can be incorrect.

For example, if two threads increase a counter at the same time, one update can be lost.

Synchronization can protect the update by making threads take turns using the same lock.

## 31. What is a Race Condition?

A race condition happens when the result depends on the timing of threads accessing shared data.

For example, two threads may both read `count = 5`, increase it and write `6`.

We expected `7`, but one update was lost.

## 32. What is the difference between `synchronized` and `volatile`?

`synchronized` uses a lock. It can protect several steps so that threads using the same lock take turns.

`volatile` makes writes to a field visible to threads reading that field.

| `synchronized` | `volatile` |
|---|---|
| Uses a lock | Does not use a lock |
| Provides visibility and mutual exclusion | Provides visibility and ordering guarantees |
| Can protect `count++` when all updates use the same lock | Does not make `count++` atomic |

### Cross question — Can we use `volatile` for a stop flag?

Yes. It is a common use.

```java
class Task {
    volatile boolean running = true;

    void stopTask() {
        running = false;
    }
}
```

One thread can change `running` to `false`, and another thread checking it can see the update.

## 33. What is an Atomic Operation?

An atomic operation happens as one indivisible action.

For example, `count++` involves reading, increasing and writing a value. Those steps can be interrupted by another thread's update.

We can use `AtomicInteger` for a safe increment.

```java
import java.util.concurrent.atomic.AtomicInteger;

class Counter {
    private final AtomicInteger count = new AtomicInteger(0);

    void increase() {
        count.incrementAndGet();
    }
}
```

## 34. What is Deadlock in Java?

Deadlock happens when threads wait for locks held by each other and cannot continue.

For example, Thread 1 holds Lock A and waits for Lock B. Thread 2 holds Lock B and waits for Lock A.

Both keep waiting.

### Cross question — How can we avoid deadlock?

One common approach is to make all threads acquire locks in the same order.

We can also avoid holding unnecessary locks.

---

# Part 7 — wait(), notify() and sleep()

## 35. What is `wait()` in Java?

`wait()` makes the current thread release the monitor of the object and wait.

We must own that object's monitor when calling `wait()`, usually by using a synchronized block.

```java
synchronized (lock) {
    lock.wait();
}
```

This example needs to be inside a method that handles or declares `InterruptedException`.

## 36. What is `notify()` in Java?

`notify()` wakes one thread waiting on the same object's monitor.

The waiting thread must acquire the monitor again before it can continue.

```java
synchronized (lock) {
    lock.notify();
}
```

### Cross question — Does `notify()` immediately release the lock?

No. The thread calling `notify()` still holds the lock until it leaves the synchronized section or otherwise releases it.

## 37. What is `notifyAll()`?

`notifyAll()` wakes all threads waiting on the same object's monitor.

They then compete to acquire the lock again.

```java
synchronized (lock) {
    lock.notifyAll();
}
```

## 38. What is the difference between `wait()` and `sleep()`?

| `wait()` | `sleep()` |
|---|---|
| Is a method of `Object` | Is a static method of `Thread` |
| Releases the monitor of the object being waited on | Keeps locks held by the thread |
| Used for communication between threads | Pauses the current thread |
| Requires ownership of the object's monitor | Does not require a monitor |

### Cross question — Why do we use `wait()` inside a loop?

A thread can wake up before the condition it needs is true.

We check the condition again after waking up.

```java
synchronized (lock) {
    while (!ready) {
        lock.wait();
    }
    // Continue when ready is true
}
```

### Cross question — Does `wait()` always wait until `notify()`?

No. It can also return because of interruption, a timeout when one is specified, or a wakeup without notification.

## 39. What is the difference between `wait()` and `notify()`?

`wait()` makes the current thread release the object's monitor and wait.

`notify()` wakes one thread waiting on that monitor.

### Cross question — Can we call `wait()` or `notify()` without holding the monitor?

No. Java throws `IllegalMonitorStateException`.

---

# Part 8 — Thread Pool and ExecutorService

## 40. What is a Thread Pool?

A thread pool manages worker threads that can be reused to run tasks.

For example, if an application receives many requests, a pool can use a limited number of workers to handle them.

A pool may create workers as needed.

## 41. Why do we use a Thread Pool?

Creating a new thread for every task can use a lot of time and memory.

A thread pool can reuse worker threads and help control how many tasks run at once.

## 42. What is ThreadPoolExecutor?

`ThreadPoolExecutor` is a Java class that manages a pool of worker threads and a queue of tasks.

It is part of the `java.util.concurrent` package.

## 43. What is ExecutorService?

`ExecutorService` is an interface used to submit tasks and manage their execution.

It provides methods such as `submit()` and `shutdown()`.

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {
        ExecutorService executor =
                Executors.newFixedThreadPool(2);

        executor.submit(() -> {
            System.out.println("Task 1");
        });

        executor.submit(() -> {
            System.out.println("Task 2");
        });

        executor.shutdown();
    }
}
```

Here, the pool uses up to two worker threads to execute tasks. The output order may vary.

## 44. What does `shutdown()` do?

`shutdown()` tells the executor to stop accepting new tasks.

Tasks already submitted can still finish.

### Cross question — Does `shutdown()` immediately stop all tasks?

No. It allows submitted tasks to finish.

`shutdownNow()` attempts to interrupt running tasks and returns tasks that had not started. Running tasks may continue if they do not respond to interruption.

## 45. What is `execute()` vs `submit()`?

`execute()` accepts a Runnable task and does not return a result handle.

`submit()` accepts a Runnable or Callable and returns a `Future`.

---

# Part 9 — Runnable, Callable and Future

## 46. What is Callable in Java?

`Callable` is an interface used for a task that can return a value and throw checked exceptions.

It has a method called `call()`.

```java
import java.util.concurrent.Callable;

class AddTask implements Callable<Integer> {
    public Integer call() {
        return 10 + 20;
    }
}
```

Here, `call()` returns `30`.

## 47. What is the difference between Runnable and Callable?

| Runnable | Callable |
|---|---|
| Has `run()` | Has `call()` |
| `run()` returns `void` | `call()` can return a value |
| Cannot declare checked exceptions from `run()` | Can declare checked exceptions from `call()` |

## 48. What is a Future?

A `Future` represents the result of a task that may still be running.

We can use `get()` to get the result. If the task has not finished, `get()` can make the current thread wait.

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args)
            throws InterruptedException, ExecutionException {

        ExecutorService executor =
                Executors.newSingleThreadExecutor();

        Callable<Integer> task = () -> 10 + 20;

        Future<Integer> future = executor.submit(task);

        try {
            System.out.println(future.get());
        } finally {
            executor.shutdown();
        }
    }
}
```

**Output**

```text
30
```

### Cross question — What happens if a Callable throws an exception?

When we call `future.get()`, the exception from the task is reported through an `ExecutionException`.

`get()` can also throw `InterruptedException` if the waiting thread is interrupted.

## 49. What is the difference between Thread and Runnable?

`Thread` represents a thread of execution.

`Runnable` represents a task that a thread can run.

We can pass a Runnable to a Thread or an executor.

---

# Part 10 — Other Important Interview Questions

## 50. What is `interrupt()` in Java?

`interrupt()` asks a thread to respond to an interruption.

For example, a thread sleeping in `Thread.sleep()` can receive an `InterruptedException`.

The thread's code decides how to respond.

## 51. Does `interrupt()` immediately stop a thread?

No. The thread needs to respond to the interruption.

We can check its interruption status using `isInterrupted()`.

## 52. What is `ThreadLocal`?

`ThreadLocal` lets each thread have its own value for the same ThreadLocal variable.

It can be useful when a value should belong to one thread.

```java
ThreadLocal<String> name = new ThreadLocal<>();

name.set("Rahul");
System.out.println(name.get());

name.remove();
```

When using thread pools, we should remove values when they are no longer needed.

## 53. Can we create multiple objects of the same Runnable?

Yes. We can also pass one Runnable object to multiple threads.

If that object has mutable shared data, we need to handle access to it safely.

## 54. What is a Virtual Thread?

A virtual thread is a lightweight thread supported by modern Java.

It is useful when an application has many tasks that spend time waiting, such as waiting for I/O.

Virtual threads became a permanent feature in Java 21.

```java
Thread t1 = Thread.startVirtualThread(() -> {
    System.out.println("Virtual thread running");
});
```

## 55. What is the difference between a Platform Thread and a Virtual Thread?

A platform thread generally maps to an operating system thread.

A virtual thread is scheduled by the JVM onto platform threads. Many virtual threads can share a smaller number of platform threads.

Virtual threads can help handle many tasks that spend time waiting.

---

# Quick Interview Revision

| Question | Simple answer |
|---|---|
| What is a thread? | A path of execution inside a program. |
| What is multithreading? | Using multiple threads to perform tasks concurrently. |
| Why do we use threads? | To handle concurrent work and improve responsiveness. |
| How do we create a thread? | Extend Thread or pass a Runnable to a Thread. |
| What is `start()`? | Starts a new thread. |
| What is `run()`? | Contains the task to execute. |
| Can we call `start()` twice? | No. It throws IllegalThreadStateException. |
| What is `sleep()`? | Pauses the current thread for a time. |
| Does sleep release locks? | No. |
| What is `join()`? | Waits for another thread to finish. |
| What is `isAlive()`? | Checks whether a thread has started and is still alive. |
| What is a daemon thread? | A thread that does not keep the JVM running by itself. |
| What are the six thread states? | NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING and TERMINATED. |
| What is synchronization? | Using locks to control access to shared work. |
| What is a race condition? | A result that depends on the timing of concurrent actions. |
| What is deadlock? | Threads waiting for each other's locks and unable to continue. |
| What is volatile? | A field modifier that provides visibility and ordering between threads. |
| Is volatile count++ atomic? | No. |
| What is wait()? | Releases an object's monitor and waits. |
| What is notify()? | Wakes one thread waiting on the object's monitor. |
| What is notifyAll()? | Wakes all threads waiting on the object's monitor. |
| What is a thread pool? | A group of managed workers that can run tasks. |
| What is ExecutorService? | An interface for submitting and managing tasks. |
| What is Runnable? | A task with a void run() method. |
| What is Callable? | A task with a call() method that can return a value. |
| What is Future? | A handle to a task's result. |
| What is interrupt()? | A request for a thread to respond to interruption. |
| What is a virtual thread? | A lightweight thread scheduled by the JVM. |

**Your thread notes cover the main interview concepts.** Focus first on `start()` vs `run()`, thread states, `sleep()` vs `wait()`, synchronization, volatile, deadlock, and Runnable vs Callable.
