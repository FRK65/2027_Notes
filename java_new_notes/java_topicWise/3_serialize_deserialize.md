# Serialization and Deserialization in Java

I've checked your notes and corrected the points that needed updating. These answers use simple language you can speak directly in an interview.

# Part 1 — Serialization Basics

## 1. What is Serialization in Java?

Serialization means converting an object's data into a stream of bytes so we can save it in a file or send it over a network.

For example, we can save a Student object's name and age in a file.

```text
Student Object → Serialization → Bytes
```

## 2. What is Deserialization in Java?

Deserialization means reading the saved bytes and creating an object from them.

```text
Bytes → Deserialization → Student Object
```

## 3. What is the difference between Serialization and Deserialization?

| Serialization | Deserialization |
|---|---|
| Converts an object into bytes | Converts bytes back into an object |
| Uses `writeObject()` | Uses `readObject()` |
| Uses `ObjectOutputStream` | Uses `ObjectInputStream` |

## 4. Why do we use Serialization?

We use Serialization when we want to save an object's data and use it later, or transfer it between Java applications.

For example, we can save a shopping cart's data and read it back when needed.

### Cross question — Is Serialization platform-independent?

Yes. We can serialize an object on Windows and deserialize it on Linux or macOS, provided the Java classes are available and compatible.

## 5. What is the Serializable interface?

`Serializable` is an interface that tells Java a class supports object serialization.

We use it like this.

```java
import java.io.Serializable;

class Student implements Serializable {
    int id;
    String name;
}
```

## 6. Why is Serializable called a marker interface?

A marker interface has no methods or fields of its own.

`Serializable` is called a marker interface because it marks a class as eligible for serialization.

### Cross question — Do we need to implement any methods from Serializable?

No. `Serializable` has no methods to implement.

## 7. What happens if a class does not implement Serializable?

If we try to serialize an ordinary object whose class does not support serialization, Java throws `NotSerializableException`.

A class can also become serializable by inheriting from a class that implements `Serializable`.

---

# Part 2 — How Serialization Works

## 8. What is ObjectOutputStream?

`ObjectOutputStream` is used to write objects to an output stream.

We use its `writeObject()` method to serialize an object.

```java
out.writeObject(student);
```

## 9. What is ObjectInputStream?

`ObjectInputStream` is used to read objects from an input stream.

We use its `readObject()` method to deserialize an object.

```java
Student student = (Student) in.readObject();
```

## 10. Why do we use type casting with readObject()?

`readObject()` returns an `Object`.

We cast it to the type we expect so we can use that class's fields and methods.

```java
Student student = (Student) in.readObject();
```

## 11. How do we serialize and deserialize an object?

Let's understand it with a complete program.

```java
import java.io.*;

class Student implements Serializable {
    private static final long serialVersionUID = 1L;

    int id;
    String name;
    transient int age;

    Student(int id, String name, int age) {
        this.id = id;
        this.name = name;
        this.age = age;
    }
}

public class Main {
    public static void main(String[] args)
            throws IOException, ClassNotFoundException {

        Student s1 = new Student(101, "Rahul", 22);

        // Serialization
        try (ObjectOutputStream out = new ObjectOutputStream(
                new FileOutputStream("student.ser"))) {
            out.writeObject(s1);
        }

        // Deserialization
        try (ObjectInputStream in = new ObjectInputStream(
                new FileInputStream("student.ser"))) {

            Student s2 = (Student) in.readObject();

            System.out.println(s2.id);
            System.out.println(s2.name);
            System.out.println(s2.age);
        }
    }
}
```

**Output**

```text
101
Rahul
0
```

### Why is age 0?

We marked `age` as `transient`, so Java skipped it while saving the object.

When we read the object back, `age` gets its default value, which is `0`.

### How does the program work?

1. We create a Student object.
2. `writeObject()` saves its state in `student.ser`.
3. `readObject()` reads the saved data.
4. Java restores the Student object.
5. The program prints its values.

---

# Part 3 — Static and Transient

## 12. What is the role of transient in Serialization?

We use `transient` when we want Java to skip a field during default serialization.

```java
class Student implements Serializable {
    String name = "Rahul";
    transient int age = 22;
}
```

Here, `name` is saved and `age` is skipped.

## 13. What happens to a transient field after Deserialization?

During default deserialization, it normally gets its default value.

- `int` becomes `0`.
- `boolean` becomes `false`.
- Object references become `null`.

### Cross question — Will a transient field keep its original value?

No. We need to restore it ourselves if we want a specific value after deserialization.

## 14. Can we serialize static variables?

Static fields are skipped by default serialization because they belong to the class.

```java
class Student implements Serializable {
    static String college = "ABC College";
    String name = "Rahul";
}
```

Here, `name` is saved as part of the object. `college` is skipped.

## 15. Can we serialize private variables?

Yes. Private instance fields are included in default serialization unless they are marked `transient`.

```java
class Student implements Serializable {
    private String name = "Rahul";
}
```

## 16. Can we use transient and static together?

Yes, but static fields are already skipped during default serialization, so adding `transient` usually has no effect.

---

# Part 4 — Inheritance and Object References

## 17. If a parent class is Serializable, is the child class also Serializable?

Yes. If the parent class implements `Serializable`, its child classes also support serialization.

```java
class Person implements Serializable {
    String name;
}

class Student extends Person {
    int age;
}
```

Here, `Student` is also Serializable.

## 18. What if the parent class is not Serializable?

The child class can still implement `Serializable`.

During deserialization, Java calls the no-argument constructor of the first non-serializable parent class.

That constructor must be accessible to the subclass.

```java
class Person {
    Person() {
        System.out.println("Person constructor");
    }
}

class Student extends Person implements Serializable {
    int age = 22;
}
```

## 19. Can we serialize an object that contains another object?

Yes. The referenced object must also support serialization if Java needs to save it.

```java
class Address implements Serializable {
    String city = "Delhi";
}

class Student implements Serializable {
    String name = "Rahul";
    Address address = new Address();
}
```

Here, Java can save both the Student and its Address.

## 20. What if a referenced object is not Serializable?

If Java tries to save that object, it throws `NotSerializableException`.

We can mark the reference field as `transient` if we do not need to save it.

```java
class Student implements Serializable {
    String name;
    transient Address address;
}
```

### Cross question — What if the reference is null?

Java can save a null reference. There is no referenced object to serialize.

## 21. Can we serialize arrays and collections?

Yes. Java arrays support serialization, and common collections such as `ArrayList` and `HashMap` also support it.

Any objects stored inside them must support serialization if Java needs to save them.

```java
ArrayList<String> names = new ArrayList<>();
names.add("Rahul");
names.add("Priya");
```

Here, the ArrayList and its String elements can be serialized.

---

# Part 5 — serialVersionUID

## 22. What is serialVersionUID?

`serialVersionUID` is a version identifier used to check whether the saved object and the current class have matching serialization versions.

```java
private static final long serialVersionUID = 1L;
```

## 23. Why do we use serialVersionUID?

We use it to manage compatibility between a saved object and the current version of its class.

For example, if we add a field to a class, we may still want to read objects saved before that field was added.

## 24. What happens if serialVersionUID does not match?

Java throws `InvalidClassException` during deserialization.

### Cross question — Does the same serialVersionUID guarantee compatibility?

No. Some changes, such as changing a field from `int` to `long`, can still be incompatible.

## 25. What happens if we do not declare serialVersionUID?

Java calculates one automatically from details of the class.

It is usually better to declare it yourself so that small class changes do not unexpectedly change the value.

## 26. Is serialVersionUID unique for every class?

No. Different classes can use the same value.

It is used along with class information to check serialization compatibility.

---

# Part 6 — Externalizable Interface

## 27. What is Externalizable?

`Externalizable` is an interface that gives us control over how an object saves and restores its data.

It extends `Serializable`.

We must provide these methods.

- `writeExternal()` — writes the data.
- `readExternal()` — reads the data.

## 28. What is the difference between Serializable and Externalizable?

| Serializable | Externalizable |
|---|---|
| Supports default serialization | We write the logic to save and restore data |
| Marker interface | Interface with methods |
| No methods are required by Serializable | Requires `writeExternal()` and `readExternal()` |
| Normal deserialization of a Serializable class skips its constructor | Uses a public no-argument constructor |

## 29. How do we use Externalizable?

```java
import java.io.*;

class Person implements Externalizable {
    private String name;
    private int age;

    public Person() {
    }

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public void writeExternal(ObjectOutput out) throws IOException {
        out.writeObject(name);
        out.writeInt(age);
    }

    @Override
    public void readExternal(ObjectInput in)
            throws IOException, ClassNotFoundException {
        name = (String) in.readObject();
        age = in.readInt();
    }
}
```

Here, we choose which values to write and read.

### Cross question — Why do we need a public no-argument constructor?

Java uses it to create the object before calling `readExternal()`.

### Cross question — Does the order of writing and reading matter?

Yes. We wrote `name` first and `age` second, so we must read them in the same order.

---

# Part 7 — Custom Serialization

## 30. Can we customize Serializable?

Yes. We can write private `writeObject()` and `readObject()` methods in the class.

These methods let us add our own logic during serialization and deserialization.

```java
private void writeObject(ObjectOutputStream out)
        throws IOException {
    out.defaultWriteObject();
}

private void readObject(ObjectInputStream in)
        throws IOException, ClassNotFoundException {
    in.defaultReadObject();
}
```

## 31. What does defaultWriteObject() do?

It writes the normal serializable fields of the class.

It skips static and transient fields.

## 32. What does defaultReadObject() do?

It reads and restores the fields written by default serialization.

## 33. Can we manually save a transient field?

Yes. We can write the field ourselves inside a custom `writeObject()` method and restore it inside `readObject()`.

```java
private void writeObject(ObjectOutputStream out)
        throws IOException {
    out.defaultWriteObject();
    out.writeInt(age);
}

private void readObject(ObjectInputStream in)
        throws IOException, ClassNotFoundException {
    in.defaultReadObject();
    age = in.readInt();
}
```

Here, we are manually saving and restoring the transient `age` field.

---

# Part 8 — Singleton and Deserialization

## 34. Can we serialize a Singleton class?

Yes. A Singleton class can implement `Serializable`.

However, ordinary deserialization can create another instance of the class.

We can use `readResolve()` to return the existing Singleton instance.

## 35. What is readResolve()?

`readResolve()` can replace the object created during deserialization with another object.

For a Singleton, we can return the existing instance.

```java
class Singleton implements Serializable {
    private static final Singleton instance = new Singleton();

    private Singleton() {
    }

    public static Singleton getInstance() {
        return instance;
    }

    private Object readResolve() {
        return instance;
    }
}
```

### Cross question — Can we use an enum for a Serializable Singleton?

Yes. Java handles enum serialization so that the same enum constant is returned during deserialization.

---

# Part 9 — Other Important Interview Questions

## 36. What is the difference between ObjectOutputStream and DataOutputStream?

`ObjectOutputStream` can write objects and primitive values.

`DataOutputStream` writes primitive values and supports methods such as `writeInt()`, `writeBoolean()` and `writeUTF()`.

## 37. Can we serialize a Thread or Socket?

Ordinary Java `Thread` and `Socket` objects do not support Java object serialization.

Trying to serialize them normally throws `NotSerializableException`.

## 38. Does the constructor run during Deserialization?

For an ordinary Serializable class, its constructor does not run during default deserialization.

The no-argument constructor of its first non-serializable parent class runs.

## 39. Does Deserialization create the same object?

It normally creates a separate object with restored data.

The restored object can have the same field values as the original object.

## 40. Can we serialize an object more than once?

Yes. However, the same `ObjectOutputStream` remembers objects it has already written.

If we change an object and write it again, the stream may write a reference to the earlier saved object.

### Cross question — How can we write the updated object again?

We can call `reset()` on the stream before writing it again.

```java
out.writeObject(student);

student.name = "Priya";

out.reset();
out.writeObject(student);
```

## 41. Can we serialize an abstract class?

An abstract class can implement `Serializable`.

When we create and serialize an object of a concrete child class, the inherited serializable fields can also be saved.

## 42. What are the advantages of Serialization?

- We can save object data and read it later.
- We can transfer object data between compatible Java applications.
- Java handles much of the work automatically.

## 43. What are the disadvantages of Serialization?

- Large objects can take time and memory to serialize.
- Class changes can cause compatibility problems.
- Reading serialized objects from untrusted sources can be dangerous.

## 44. Is it safe to deserialize data from an unknown source?

Java object deserialization can run code in the classes being read.

Avoid deserializing data from untrusted sources. For applications exchanging simple data, a format such as JSON is often easier to manage.

## 45. Is Java Serialization the same as sending JSON through a REST API?

No. Java object serialization uses Java's object stream format.

A REST API commonly sends data as JSON. Converting an object to JSON is also called serialization, but it uses a different format.

---

# Quick Interview Revision

| Question | Simple answer |
|---|---|
| What is Serialization? | Converting object data into bytes. |
| What is Deserialization? | Reading bytes to recreate an object. |
| What is Serializable? | A marker interface that supports Java object serialization. |
| What is Externalizable? | An interface that lets us write our own save and restore logic. |
| What is `writeObject()`? | Writes an object to an ObjectOutputStream. |
| What is `readObject()`? | Reads an object from an ObjectInputStream. |
| Are static fields saved by default? | No. |
| Are transient fields saved by default? | No. |
| What is serialVersionUID? | A value used to check serialization version compatibility. |
| What is NotSerializableException? | It occurs when Java tries to save an object that does not support serialization. |
| What is InvalidClassException? | It can occur when the saved class and current class are incompatible. |
| Can private fields be serialized? | Yes, unless skipped by the serialization rules. |
| Is a child of a Serializable class Serializable? | Yes. |
| Can a referenced object be non-serializable? | Yes, if it is null, skipped, or handled through custom serialization. |
| What is readResolve()? | It can replace the object returned during deserialization. |
| Does Externalizable need a public no-argument constructor? | Yes. |
| Does Serializable normally call its class constructor on read? | No. |
| Can we customize Serializable? | Yes, using private `writeObject()` and `readObject()` methods. |
| Can we deserialize data from an unknown source safely by default? | No. Avoid using Java object deserialization with untrusted data. |

**Most important topics for your interview** are Serialization vs Deserialization, Serializable vs Externalizable, `transient`, `static`, `serialVersionUID`, constructor behaviour, and `readResolve()`.

Try the program in Question 11 yourself. Change `age` from `transient int age` to `int age`, run it again, and compare the output.
