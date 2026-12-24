
# Part 2 : String, StringBuilder and StringBuffer in Java

In Java, String, StringBuilder, and StringBuffer are used to store and manipulate text. 
However, they differ in how they handle changes to a string, memory, and thread safety.

---
1. A `String` is an object used to store a sequence of characters.
2. `StringBuilder` is a class in Java used to create and modify strings without creating a new object every time.
3. `StringBuffer` is also used to create and modify strings, it is also mutable and The main difference is that StringBuffer is thread-safe because its methods are synchronized.
   
**My recommendation**: Remember these three key points for interviews:

| Class | One-Line Explanation |
|---|---|
| String | Immutable : Once created, its value cannot be changed |
| StringBuilder | Mutable : not synchronized : Faster for repeated string modifications in single-threaded scenarios. |
| StringBuffer | Mutable : synchronized : Useful when multiple threads need synchronized access to the same object. |

These three differences are the foundation for understanding String handling in Java.

## Difference between String, StringBuilder, and StringBuffer

This is an important Java interview question.

| Feature | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Mutability | Immutable | Mutable | Mutable |
| Thread-safe | Yes (due to immutability) | No | Yes |
| Synchronized | No | No | Yes |
| Performance for repeated modifications | Generally slower | Faster | Generally slower than StringBuilder |
| Introduced | Java 1.0 | Java 1.5 | Java 1.0 |
| append() method | No | Yes | Yes but synchronized  append() method |



## 1. What is String in Java?

A `String` is an object used to store a sequence of characters.

The most important thing about String is that **it is immutable**, which means once a String object is created, its value cannot be changed.

### Example

```java
String str = "Hello";

str.concat(" World");

System.out.println(str);
```

**Output:**

```text
Hello
```

### Why?

Because `concat()` creates a new String instead of modifying the original String.

To store the updated value you have to assign to new str1 or same str then print.

## 2. What is StringBuilder in Java?

`StringBuilder` is a class in Java used to create and modify strings without creating a new object every time.

The most important thing about StringBuilder is that **it is mutable**.

Mutable means we can change the existing object's content.

### Example

```java
StringBuilder sb = new StringBuilder("Hello");

sb.append(" World");

System.out.println(sb);
```

**Output:**

```text
Hello World
```

### Explanation

- StringBuilder creates an object containing "Hello".
- append() adds " World" to the existing object.
- It does not create a new StringBuilder object for every append operation.

### Other useful StringBuilder methods

```java
StringBuilder sb = new StringBuilder("Hello");

sb.append(" Java");       // Add text
sb.insert(5, " World");   // Insert text
sb.replace(0, 5, "Hi");   // Replace text
sb.delete(0, 3);          // Delete characters
sb.reverse();             // Reverse text

System.out.println(sb);
```

---

## 3. What is StringBuffer in Java?

`StringBuffer` is also used to create and modify strings.

Like StringBuilder, **StringBuffer is mutable**.

The main difference is that StringBuffer is thread-safe because its methods are synchronized.

### Example

```java
StringBuffer sb = new StringBuffer("Hello");

sb.append(" World");

System.out.println(sb);
```

**Output:**

```text
Hello World
```

StringBuffer also provides methods like:

- append()
- insert()
- replace()
- delete()
- reverse()

---

## 5. Understanding the Difference with an Example

Suppose we want to append "Java" 1,000 times.

### Using String

```java
String str = "";

for (int i = 0; i < 1000; i++) {
    str = str + "Java";
}
```

Every concatenation creates a new String object, which can cause unnecessary object creation.

### Using StringBuilder

```java
StringBuilder sb = new StringBuilder();

for (int i = 0; i < 1000; i++) {
    sb.append("Java");
}
```

StringBuilder modifies its existing character sequence, making it more efficient for repeated modifications.

### Using StringBuffer

```java
StringBuffer sb = new StringBuffer();

for (int i = 0; i < 1000; i++) {
    sb.append("Java");
}
```

This also modifies the existing character sequence, but synchronized methods add some overhead.

---

## Difference between append() in StringBuilder and StringBuffer
Both classes have an append() method, but internally they handle thread synchronization differently.

StringBuilder:

```java
public StringBuilder append(String str) {
    super.append(str);
    return this;
}
```
StringBuffer (conceptually):

```java
public synchronized StringBuffer append(String str) {
    super.append(str);
    return this;
}
```
These are simplified examples to demonstrate the difference, not the complete JDK implementations.

Notice the keyword:

```java
synchronized
```
**StringBuilder**: Does not use synchronization.

**StringBuffer**: Uses synchronization.



## 6. When Should We Use Each One?

### String

Use String when the value should not change.

Examples:
- Name
- Email
- Fixed messages

### StringBuilder

Use StringBuilder when frequent modifications are needed.

Examples:
- Loops
- Dynamic text generation
- Building SQL queries

### StringBuffer

Use StringBuffer when synchronized modification is required.

Example:
- Multiple threads modifying the same StringBuffer object.

---

## 7. Important Java Interview Questions

1. Why is String immutable in Java?
2. What is the difference between == and .equals() in String?
3. What is the difference between append() and concat()?
4. Why is StringBuilder faster than StringBuffer?
5. Is StringBuilder thread-safe?
6. Can we convert StringBuilder into String?

### Answer: Can we convert StringBuilder into String?

Yes! We can use the `toString()` method.

```java
StringBuilder sb = new StringBuilder("Hello");

String str = sb.toString();

System.out.println(str);
```

**Output:**

```text
Hello
```
---
