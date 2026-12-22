# Transient Keyword in Java


## 1. What is the `transient` keyword in Java?

The `transient` keyword is used when we don't want a field to be saved during default serialization.

When we serialize an object, Java normally saves its instance fields. If we mark a field as `transient`, Java skips that field.

```java
class Student {
    String name = "Rahul";
    transient String password = "abc123";
}
```

Here, `name` can be saved during serialization, but `password` is skipped.

### Cross question — Why do we use `transient`?

We use `transient` when we don't need to save a particular field of an object.

For example, we may want to skip a password, temporary data or a calculated value when saving an object.

---

## 2. What is serialization in Java?

Serialization means converting an object into a form of bytes so we can save it in a file or send it over a network.

For example, we can save a Student object's data in a file and read it back later.

```text
Student Object
      ↓
Serialization
      ↓
Saved Bytes
```

### Cross question — What is deserialization?

Deserialization means reading the saved bytes and creating an object from them.

```text
Saved Bytes
      ↓
Deserialization
      ↓
Student Object
```

### Cross question — How do we make a class serializable?

We can make a class support Java object serialization by implementing the `Serializable` interface.

```java
import java.io.Serializable;

class Student implements Serializable {
    String name = "Rahul";
    transient String password = "abc123";
}
```

---

## 3. What happens to a transient variable after deserialization?

When we read the saved object back, Java does not restore the original value of the transient field during default deserialization.

It normally gets its default value unless we restore it ourselves.

```java
class Student implements java.io.Serializable {
    String name = "Rahul";
    transient String password = "abc123";
    transient int age = 22;
    transient boolean active = true;
}
```

After default deserialization, the values will be

```text
name = Rahul
password = null
age = 0
active = false
```

The transient fields were skipped when the object was saved.

### Cross question — What are the default values of transient fields?

They get the same default values as other Java fields.

| Data type | Default value |
|---|---|
| `int`, `long`, `byte`, `short` | `0` |
| `float`, `double` | `0.0` |
| `boolean` | `false` |
| `char` | `'\u0000'` |
| `String` and other references | `null` |

### Cross question — If we already gave a value to a transient field, will it keep that value?

Normally, no. During default deserialization, Java does not run the constructor or field initializers of the serializable class.

For example,

```java
transient int age = 22;
```

After deserialization, `age` will normally be `0`.

---

## 4. Can we use `transient` with methods, classes or blocks?

No. We can use `transient` only with fields.

We cannot use it with methods, classes, constructors or blocks.

### Cross question — Can we use `transient` with local variables?

No. A local variable is a variable declared inside a method or block.

```java
class Demo {
    void show() {
        // transient int count = 10; // Compilation error
    }
}
```

---

## 5. Can we overload or override a transient method?

No. Java does not allow us to declare a method as transient.

We can use `transient` with fields only.

A method can still read or change a transient field.

---

## 6. Can we make a class, interface or abstract class transient?

No. We cannot declare a class, interface or abstract class as transient.

However, an abstract class can have transient fields.

```java
abstract class Employee {
    transient String temporaryData;
}
```

Here, the `temporaryData` field is transient.

### Cross question — Can we inherit a class that has transient fields?

Yes. A child class can extend a class that has transient fields.

```java
class Parent implements java.io.Serializable {
    protected transient int tempNumber = 100;
}

class Child extends Parent {
    int age = 22;
}
```

When we serialize a Child object, `tempNumber` is skipped during default serialization.

The `age` field is included.

---

## 7. When should we use `transient`?

We should use `transient` when we don't need to save a field with the object.

For example,

- **Sensitive data** — when we want to skip a password during default serialization.
- **Calculated data** — when we can calculate the value again later.
- **Temporary data** — when the value is only needed while the program is running.
- **Cached data** — when we can create the cached value again after reading the object.

```java
class Product implements java.io.Serializable {
    int price = 100;
    int quantity = 5;

    transient int total;
}
```

Here, we can calculate `total` again using `price * quantity`.

We can also use the Java `transient` keyword to skip a field in default Java serialization. Other tools that save objects may follow different rules.

### Cross question — When should we avoid using `transient`?

We should avoid using `transient` when we need the field's value after reading the saved object.

For example, if we need to save a student's name, we should leave the `name` field non-transient.

---

## 8. Can we use `transient` and `static` together?

Yes. We can use `transient` and `static` together.

```java
class Demo implements java.io.Serializable {
    static transient int count = 10;
}
```

`static` means the variable belongs to the class.

Static fields are already skipped during default object serialization because they belong to the class.

So, adding `transient` to a static field usually has no benefit.

### Cross question — Why are static variables not serialized?

Static variables belong to the class.

Serialization normally saves the data of an individual object.

```java
class Student implements java.io.Serializable {
    String name = "Rahul";
    static String college = "ABC College";
}
```

Here, `name` is saved during default serialization.

`college` is skipped because it is static.

---

## 9. Can we use `transient` and `volatile` together?

Yes. We can use both keywords together.

`transient` means the field is skipped during default serialization.

`volatile` makes changes to the field visible to other threads reading it.

```java
class Task implements java.io.Serializable {
    transient volatile boolean running = true;
}
```

Here, `running` can be read and updated by different threads.

When we serialize the object, Java skips `running`.

### Cross question — Does `transient` make a variable thread safe?

No. `transient` is used for serialization.

It does not control how threads read or change a variable.

---

## 10. Can we use `transient` and `final` together?

Yes. We can use `transient` and `final` together.

`final` means the variable can be assigned only once.

`transient` means the field is skipped during default serialization.

```java
class Student implements java.io.Serializable {
    String name;
    final transient int tempId;

    Student(String name, int tempId) {
        this.name = name;
        this.tempId = tempId;
    }
}
```

Here, `tempId` is assigned once when we create the object.

When we serialize the object, Java skips `tempId`.

### Cross question — What happens to a final transient field after deserialization?

It normally gets its default value because the field was skipped and the Student constructor does not run during default deserialization.

In the example above, `tempId` will normally be `0` after deserialization.

This is something to remember when using `final` and `transient` together.

---

## 11. Can we use `transient` and `synchronized` together?

Yes, we can use them in the same class.

`transient` is used with fields.

`synchronized` is used with methods or blocks to control access using a lock.

```java
class Counter implements java.io.Serializable {
    transient int count = 0;

    synchronized void increase() {
        count++;
    }
}
```

Here, `count` is skipped during default serialization.

`synchronized` allows only one thread at a time to run `increase()` on the same Counter object.

### Cross question — Can we declare a field as both `transient` and `synchronized`?

No. Java does not allow `synchronized` on fields.

```java
class Demo {
    // transient synchronized int count; // Compilation error
}
```

---

## 12. Can we serialize a transient field manually?

Yes. We can write our own code to save and restore a transient field.

Java provides methods such as `writeObject()` and `readObject()` for this.

```java
import java.io.*;

class Student implements Serializable {
    String name = "Rahul";
    transient int age = 22;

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
}
```

Here, Java's default serialization skips `age`.

We save `age` ourselves using `writeInt()` and read it back using `readInt()`.

### Cross question — Why would we do this?

We may want to save a field in a special way or calculate its value when reading the object back.

---

## 13. Does `transient` affect the fields of another object?

No. It affects the field on which we write `transient`.

For example,

```java
class Address implements java.io.Serializable {
    String city = "Delhi";
    transient String temporaryCode = "123";
}

class Student implements java.io.Serializable {
    String name = "Rahul";
    Address address = new Address();
}
```

When we serialize a Student object, Java can also serialize the Address object.

The `city` field is included, but `temporaryCode` is skipped.

### Cross question — What if we make the whole `address` field transient?

```java
class Student implements java.io.Serializable {
    String name = "Rahul";
    transient Address address = new Address();
}
```

Now Java skips the `address` field during default serialization.

After deserialization, `address` will normally be `null`.

---

## 14. What happens if we change the class after serialization?

Sometimes we save an object and later change the class by adding or removing fields.

Java can handle some class changes during deserialization.

However, if the saved object and the current class are incompatible, Java can throw an `InvalidClassException`.

### Cross question — What is `serialVersionUID`?

`serialVersionUID` is a number used to help check whether a saved class and the current class are compatible.

```java
class Student implements java.io.Serializable {
    private static final long serialVersionUID = 1L;

    String name;
    transient int age;
}
```

If we do not declare it, Java calculates one automatically.

We can declare it ourselves to manage compatibility when the class changes. Some changes can still make the class incompatible.

---

# Small Coding Practice

This program will help you understand what happens to a transient field when we save and read an object.

```java
import java.io.*;

class Student implements Serializable {
    private static final long serialVersionUID = 1L;

    String name;
    transient int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

public class Main {
    public static void main(String[] args)
            throws IOException, ClassNotFoundException {

        Student s1 = new Student("Rahul", 22);

        // Save the object
        try (ObjectOutputStream out = new ObjectOutputStream(
                new FileOutputStream("student.ser"))) {
            out.writeObject(s1);
        }

        // Read the object
        try (ObjectInputStream in = new ObjectInputStream(
                new FileInputStream("student.ser"))) {

            Student s2 = (Student) in.readObject();

            System.out.println(s2.name);
            System.out.println(s2.age);
        }
    }
}
```

**Output**

```text
Rahul
0
```

### Why is the age `0`?

We gave `age` the value `22` when we created the first object.

But we declared `age` as transient.

When Java saved the object, it skipped `age`.

When we read the object back, `age` got its default value, which is `0`.

### How does this program work?

1. We create a Student object with name `Rahul` and age `22`.
2. `writeObject()` saves the object in `student.ser`.
3. Java skips the transient `age` field.
4. `readObject()` reads the saved object.
5. The name is restored to `Rahul`.
6. The age gets its default value of `0`.

---

# Quick Interview Revision

| Question | Simple answer |
|---|---|
| What is `transient`? | It tells Java to skip a field during default serialization. |
| Why do we use it? | To avoid saving fields that we don't need to save. |
| Can we use it with methods? | No. |
| Can we use it with classes? | No. |
| Can we use it with local variables? | No. |
| Can we use it with static? | Yes, but static fields are already skipped. |
| Can we use it with final? | Yes. |
| Can we use it with volatile? | Yes. |
| What happens after deserialization? | The field normally gets its default value. |
| Can we save a transient field manually? | Yes, by writing our own serialization code. |
| Does transient stop us from changing a variable? | No. |
| Does transient make a variable thread safe? | No. |

### Most important answer to remember for an interview

**The `transient` keyword is used when we don't want to save a field during default serialization. When we read the object back, the transient field normally gets its default value. We commonly use it for temporary data or values that we can calculate again.**
