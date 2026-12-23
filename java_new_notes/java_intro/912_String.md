# String, StringBuilder, StringBuffer and CharSequence in Java

# String Basics

## 1. What is a String in Java?

A String is an object that represents a sequence of characters. We use it to store and work with text.

```java
String name = "Rahul";
```

Here, `"Rahul"` is a String.

### Cross question — Is String a primitive data type?

No. String is a reference data type because it is a class in Java.

---

## 2. What is the String class in Java?

The String class provides methods to create and work with strings.

It belongs to the `java.lang` package, so we do not need to import it.

```java
String name = "Rahul";

System.out.println(name.length()); // output is 5
```
### Cross question — Is the String class final?

Yes. The String class is final, so we cannot extend it.

```java
// class MyString extends String { } // Compilation error
```

---

## 3. How we can create a String in Java?

We commonly create a String in two ways.

**Using a string literal**

```java
String s1 = "Hello";
```

**Using the `new` keyword**

```java
String s2 = new String("Hello");
```

We can also create a String from a character array.

```java
char[] ch = {'J', 'a', 'v', 'a'};
String s3 = new String(ch);

System.out.println(s3);
```

Output

```text
Java
```

### Cross question — Is a character array the same as a String?

No. A character array can be changed after creation. A String object cannot be changed.

```java
char[] ch = {'J', 'a', 'v', 'a'};
ch[0] = 'L';

System.out.println(ch);
```

Output

```text
Lava
```

---

## 4. What is String immutability?

String immutability means that once a String object is created, its value cannot be changed.

If we change a String variable to hold different text, it refers to a different String object.

```java
String s = "Hello";

s = s + " World";

System.out.println(s); 
//output : Hello World
```
Here, the original `"Hello"` object has not changed. The variable `s` now refers to a String containing `"Hello World"`.
and 

```java
String s = "java";

 s.concat(" World");

System.out.println(s); 
//output : java only because java world is different string
```
Here, the original `"java"` object has not changed. The variable `s` refering same java String you have to assign it after concat if you want java world


### Cross question — Can we change a String in Java?

We cannot change the contents of an existing String object.

We can assign a different String to the same variable.

```java
String name = "Rahul";
name = "Priya";
```

Here, `name` first refers to `"Rahul"` and then refers to `"Priya"`.

---

## 5. Why are Strings immutable in Java?

Strings are immutable for several reasons.

- **Memory efficiency** — Different variables can safely share the same String object.
- **Thread safety** — Multiple threads can read the same String object without changing its contents.
- **Stable hashing** — A String's hash code stays the same, which makes it useful as a key in a HashMap.
- **String pool** — Java can safely reuse the same String object for identical literals.
- **Predictable behaviour** — Another part of the program cannot change the contents of a String object you are using.

### Cross question — Does immutable mean a String variable is final?

No. A String object is immutable, but a String variable can be reassigned.

```java
String s = "Java";
s = "Python"; // Allowed
```

If we declare the variable as final, we cannot reassign it.

```java
final String s = "Java";
// s = "Python"; // Compilation error
```

---

## 6. What happens when we call a method like `toUpperCase()` on a String?

The method returns a String with the requested result. The original String stays unchanged.

```java
String s = "java";

s.toUpperCase();

System.out.println(s);
```

Output

```text
java
```

To keep the result, we can assign it to a variable.

```java
String s = "java";
s = s.toUpperCase();

System.out.println(s);
```

Output

```text
JAVA
```

### Cross question — Does every String method create a new object?

No. Some methods only read information, such as `length()`.

Some methods can also return the same String object when no change is needed.

---

# Part 2 — String Pool and Memory

## 7. What is the String Pool in Java?

In Java, String Pool is a special memory area where Java stores and reuses String literals to save memory.
When we use the same string literal more than once, Java can reuse the same object.

```java
String s1 = "Java";
String s2 = "Java";

System.out.println(s1 == s2);
```

Output

```text
true
```

Here, both variables refer to the same pooled String object.

### Cross question — Why do we need the String Pool?

We need the String Pool to save memory.

If many variables use the same string literal, they can share one String object.

---

## 8. Where is the String Pool stored?

String Pool is a special area maintained inside the Java Heap memory.
In modern Java implementations such as HotSpot, pooled String objects are stored in the heap.

Both pooled Strings and Strings created using `new` are heap objects in the usual JVM memory model.

### Cross question — Can pooled Strings be garbage collected?

Yes. A pooled String can be garbage collected when it is no longer reachable.

Being in the String Pool does not make it live forever.

---

## 9. What is the difference between a String literal and `new String()`?

A String literal can reuse an existing String from the pool.

`new String()` creates a separate String object.

```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");

System.out.println(s1 == s2);
System.out.println(s1 == s3);
```

Output

```text
true
false
```

Here, `s1` and `s2` refer to the same pooled object.

`s3` refers to a separate object created using `new`.

### Cross question — How many objects are created by `new String("Hello")`?

The `new` keyword creates one new String object.

The literal `"Hello"` also refers to a pooled String. If that pooled String does not already exist, it must be created too.

So we often say one or two String objects, depending on whether the literal already exists.

### Cross question — Which is better to use?

For normal text, we usually use a String literal.

```java
String name = "Rahul";
```

Using `new String("Rahul")` usually creates an unnecessary extra object.

---

## 10. What is the `intern()` method in Java?

The `intern()` method returns the pooled String for the same content.

If the pool already contains an equal String, it returns that reference.

Otherwise, it adds the String to the pool and returns its reference.

```java
String s1 = "Java";
String s2 = new String("Java");

String s3 = s2.intern();

System.out.println(s1 == s2);
System.out.println(s1 == s3);
```

Output

```text
false
true
```

Here, `s3` refers to the pooled String.

### Cross question — Does `intern()` change the original String object?

No. It returns the pooled reference. The original String object remains unchanged.

---

# Part 3 — String Comparison

## 11. What is the difference between `==` and `equals()` in Java?

`==` checks whether two references point to the same object.

`equals()` checks whether two Strings have the same content.

```java
String s1 = "Java";
String s2 = new String("Java");

System.out.println(s1 == s2);
System.out.println(s1.equals(s2));
```

Output

```text
false
true
```

Here, both Strings contain `"Java"`, but they are different objects.

### Cross question — Which should we use to compare String values?

We should use `equals()` when we want to compare the text.

```java
String a = "Hello";
String b = "Hello";

System.out.println(a.equals(b));
```

Output

```text
true
```

---

## 12. What is `equalsIgnoreCase()`?

The `equalsIgnoreCase()` method compares two Strings without considering uppercase and lowercase differences.

```java
String s1 = "Java";
String s2 = "JAVA";

System.out.println(s1.equals(s2));
System.out.println(s1.equalsIgnoreCase(s2));
```

Output

```text
false
true
```

---

## 13. What is `compareTo()` in Java?

The `compareTo()` method compares two Strings based on their character order.

It returns an `int`.

- Negative value — the first String comes before the second.
- Zero — both Strings are equal.
- Positive value — the first String comes after the second.

```java
System.out.println("Apple".compareTo("Banana"));
System.out.println("Java".compareTo("Java"));
```

Output

```text
-1
0
```

### Cross question — Does `compareTo()` return a boolean?

No. It returns an `int`.

### Cross question — Is `compareTo()` case-sensitive?

Yes. We can use `compareToIgnoreCase()` when we want to ignore case differences.

---

## 14. What is the difference between `equals()` and `compareTo()`?

| Question | `equals()` | `compareTo()` |
|---|---|---|
| What does it do? | Checks whether content is equal | Compares content in order |
| Return type | `boolean` | `int` |
| Equal Strings | `true` | `0` |
| Common use | Checking equality | Sorting |

---

## 15. What happens if we call `equals()` on a null String?

Java throws a `NullPointerException` because there is no object on which to call the method.

```java
String s = null;

// s.equals("Java"); // NullPointerException
```

We can compare safely like this.

```java
System.out.println("Java".equals(s));
```

Output

```text
false
```

### Cross question — How can we compare two Strings if either can be null?

We can use `Objects.equals()`.

```java
String a = null;
String b = null;

System.out.println(java.util.Objects.equals(a, b));
```

Output

```text
true
```

---

# Part 4 — String Methods

## 16. What is `length()`?

The `length()` method returns the number of UTF-16 character units in a String.

For simple English text, this is the number of characters we see.

```java
String s = "Hello";

System.out.println(s.length());
```

Output

```text
5
```

### Cross question — Does `length()` count every emoji as one character?

Not always. Some emojis take two UTF-16 units.

For example, `"😀".length()` returns `2`.

---

## 17. What is `charAt()`?

The `charAt()` method returns the character at a given index.

String indexing starts at `0`.

```java
String s = "Hello";

System.out.println(s.charAt(0));
System.out.println(s.charAt(1));
```

Output

```text
H
e
```

### Cross question — What happens if we give an invalid index?

Java throws a `StringIndexOutOfBoundsException`.

```java
String s = "Hello";

// s.charAt(5); // Exception
```

The valid indexes are `0` to `4`.

---

## 18. What is `substring()`?

The `substring()` method returns a part of a String.

```java
String s = "Hello";

System.out.println(s.substring(1, 4));
```

Output

```text
ell
```

The starting index is included. The ending index is excluded.

```text
H e l l o
0 1 2 3 4
```

### Cross question — Can we use `substring()` with one argument?

Yes. It returns the text from that index to the end.

```java
System.out.println("Hello".substring(2));
```

Output

```text
llo
```

---

## 19. What is String concatenation?

String concatenation means joining two or more Strings.

We can use `+` or `concat()`.

```java
String first = "Hello";
String second = "World";

System.out.println(first + " " + second);
System.out.println(first.concat(" ").concat(second));
```

Output

```text
Hello World
Hello World
```

### Cross question — What happens if we use `+` with a String and an integer?

Java converts the number to text when performing String concatenation.

```java
System.out.println("Age: " + 22);
```

Output

```text
Age: 22
```

### Cross question — What is the output of `"Java" + 10 + 20`?

```java
System.out.println("Java" + 10 + 20);
```

Output

```text
Java1020
```

Java joins from left to right.

```java
System.out.println("Java" + (10 + 20));
```

Output

```text
Java30
```

---

## 20. What is `replace()`?

The `replace()` method replaces matching characters or text and returns the result.

```java
String s = "Hello World";

System.out.println(s.replace('o', 'a'));
```

Output

```text
Hella Warld
```

The original String remains unchanged.

### Cross question — What is the difference between `replace()` and `replaceAll()`?

`replace()` replaces literal characters or text.

`replaceAll()` uses a regular expression to find matches.

```java
System.out.println("a.b.c".replace(".", "-"));
```

Output

```text
a-b-c
```

---

## 21. What are `toUpperCase()` and `toLowerCase()`?

`toUpperCase()` returns uppercase text.

`toLowerCase()` returns lowercase text.

```java
String s = "Hello Java";

System.out.println(s.toUpperCase());
System.out.println(s.toLowerCase());
```

Output

```text
HELLO JAVA
hello java
```

### Cross question — Does the original String change?

No. We need to store the returned result if we want to use it later.

---

## 22. What is `trim()`?

The `trim()` method removes leading and trailing characters up to the space character, including ordinary spaces.

```java
String s = "  Hello Java  ";

System.out.println(s.trim());
```

Output

```text
Hello Java
```

It does not remove spaces between words.

### Cross question — What is the difference between `trim()` and `strip()`?

`strip()` handles a wider range of Unicode whitespace characters.

`trim()` uses the older rule for removing characters from the ends.

---

## 23. What is `contains()`?

The `contains()` method checks whether a String contains particular text.

It returns `true` or `false`.

```java
String s = "Hello Java";

System.out.println(s.contains("Java"));
System.out.println(s.contains("Python"));
```

Output

```text
true
false
```

### Cross question — Is `contains()` case-sensitive?

Yes.

```java
System.out.println("Hello Java".contains("java"));
```

Output

```text
false
```

---

## 24. What are `startsWith()` and `endsWith()`?

`startsWith()` checks the beginning of a String.

`endsWith()` checks the end of a String.

```java
String s = "Hello.java";

System.out.println(s.startsWith("Hello"));
System.out.println(s.endsWith(".java"));
```

Output

```text
true
true
```

---

## 25. What are `indexOf()` and `lastIndexOf()`?

`indexOf()` returns the index of the first matching character or text.

`lastIndexOf()` returns the index of the last match.

```java
String s = "Java";

System.out.println(s.indexOf('a'));
System.out.println(s.lastIndexOf('a'));
```

Output

```text
1
3
```

### Cross question — What happens if the character is not found?

Both methods return `-1`.

```java
System.out.println("Java".indexOf('z'));
```

Output

```text
-1
```

---

## 26. What is `split()`?

The `split()` method breaks a String into an array of Strings using a pattern.

```java
String s = "Apple,Banana,Orange";

String[] fruits = s.split(",");

for (String fruit : fruits) {
    System.out.println(fruit);
}
```

Output

```text
Apple
Banana
Orange
```

### Cross question — Does `split()` accept a normal character or a pattern?

It accepts a regular expression.

Some characters have special meanings in regular expressions. To split on a literal dot, we can write

```java
String[] parts = "a.b.c".split("\\.");
```

---

## 27. What is `String.join()`?

`String.join()` joins multiple Strings using a separator.

```java
String result = String.join("-", "2026", "12", "22");

System.out.println(result);
```

Output

```text
2026-12-22
```

### Cross question — Is `join()` a static method?

Yes. We call it using the String class name.

---

## 28. What is `String.valueOf()`?

`String.valueOf()` converts a value into a String.

```java
int age = 22;

String s = String.valueOf(age);

System.out.println(s);
```

Output

```text
22
```

### Cross question — How do we convert a String into an integer?

We can use `Integer.parseInt()`.

```java
String s = "123";

int number = Integer.parseInt(s);

System.out.println(number);
```

Output

```text
123
```

### Cross question — What happens if we use `Integer.parseInt("Hello")`?

Java throws a `NumberFormatException` because `"Hello"` is not a valid integer.

---

## 29. What is the difference between `isEmpty()` and `isBlank()`?

`isEmpty()` checks whether the String has zero length.

`isBlank()` checks whether the String is empty or contains only whitespace.

```java
String s = "   ";

System.out.println(s.isEmpty());
System.out.println(s.isBlank());
```

Output

```text
false
true
```

`isBlank()` is available from Java 11.

---

# Part 5 — StringBuilder

## 30. What is StringBuilder in Java?

StringBuilder is a class used to work with text that we want to change frequently.

It is mutable, which means we can change the contents of the same object.

```java
StringBuilder sb = new StringBuilder("Hello");

sb.append(" World");

System.out.println(sb);
```

Output

```text
Hello World
```

Here, the same StringBuilder object holds the updated text.

---

## 31. What is the difference between String and StringBuilder?

String is immutable. We cannot change the contents of an existing String object.

StringBuilder is mutable. We can change its contents.

```java
String s = "Hello";
s = s + " World";

StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");
```

Here, `s` refers to the result of concatenation.

`sb` is the same StringBuilder object with updated contents.

### Cross question — Why use StringBuilder inside a loop?

When we repeatedly join Strings inside a loop, we can create many intermediate Strings.

StringBuilder lets us build the text using the same builder, which is often more efficient.

```java
StringBuilder sb = new StringBuilder();

for (int i = 1; i <= 3; i++) {
    sb.append(i);
}

System.out.println(sb);
```

Output

```text
123
```

---

## 32. Is StringBuilder thread-safe?

No. StringBuilder does not synchronize its operations.

If multiple threads change the same StringBuilder object at the same time, the result can be incorrect.

We usually use it when one thread is working with the builder.

---

## 33. What are the common methods of StringBuilder?

| Method | What it does |
|---|---|
| `append()` | Adds text at the end |
| `insert()` | Adds text at a given position |
| `delete()` | Removes a range of characters |
| `replace()` | Replaces a range of characters |
| `reverse()` | Reverses the text |
| `length()` | Returns the current length |
| `capacity()` | Returns the current capacity |
| `toString()` | Returns the text as a String |

```java
StringBuilder sb = new StringBuilder("Java");

sb.append(" Notes");
System.out.println(sb);

sb.insert(0, "Core ");
System.out.println(sb);
```

Output

```text
Java Notes
Core Java Notes
```

---

## 34. How can we reverse a String using StringBuilder?

We can use the `reverse()` method.

```java
StringBuilder sb = new StringBuilder("Java");

sb.reverse();

System.out.println(sb);
```

Output

```text
avaJ
```

### Cross question — Does String have a `reverse()` method?

No. String does not have a `reverse()` method.

We can convert it into a StringBuilder and reverse it.

```java
String s = "Hello";

String reversed = new StringBuilder(s).reverse().toString();

System.out.println(reversed);
```

Output

```text
olleH
```

---

## 35. What is `toString()` in StringBuilder?

It returns the current text as a String.

```java
StringBuilder sb = new StringBuilder("Hello");

String s = sb.toString();

System.out.println(s);
```

Output

```text
Hello
```

### Cross question — If we change the builder later, does the String also change?

No.

```java
StringBuilder sb = new StringBuilder("Java");
String s = sb.toString();

sb.append(" World");

System.out.println(s);
System.out.println(sb);
```

Output

```text
Java
Java World
```

The String keeps the text it had when we called `toString()`.

---

# Part 6 — StringBuffer

## 36. What is StringBuffer in Java?

StringBuffer is a class used to work with text that can be changed.

It is mutable, like StringBuilder.

Its methods are synchronized, which helps when multiple threads use the same object.

```java
StringBuffer sb = new StringBuffer("Hello");

sb.append(" World");

System.out.println(sb);
```

Output

```text
Hello World
```

---

## 37. Is StringBuffer thread-safe?

Yes. StringBuffer synchronizes its individual operations.

This helps when multiple threads access the same StringBuffer object.

If several operations must happen together, we may still need additional synchronization.

---

## 38. What is the difference between StringBuilder and StringBuffer?

Both are mutable and can change their contents.

StringBuilder does not synchronize its operations.

StringBuffer synchronizes its methods.

| StringBuilder | StringBuffer |
|---|---|
| Mutable | Mutable |
| Not synchronized | Synchronized methods |
| Usually preferred when one thread uses it | Useful when threads share the same buffer |
| Often faster in single-threaded work | Synchronization can add overhead |

### Cross question — Which should we use in normal programs?

We usually use StringBuilder when we need frequent changes to text and the builder is not shared between threads.

---

## 39. What is the difference between String, StringBuilder and StringBuffer?

| Feature | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Can contents change? | No | Yes | Yes |
| Thread safety | Immutable object | Not synchronized | Synchronized operations |
| Frequent changes | Often less efficient | Usually a good choice | Useful for shared synchronized operations |
| Example | `String s = "Hi";` | `new StringBuilder("Hi")` | `new StringBuffer("Hi")` |

### Cross question — Which is fastest?

For repeated changes in one thread, StringBuilder is often a good choice.

The actual speed depends on the program and the operations being performed.

### Cross question — Can we use `==` or `equals()` to compare two StringBuilders by content?

Neither checks their text content in the way String's `equals()` does.

We can convert them to Strings and compare them.

```java
StringBuilder a = new StringBuilder("Java");
StringBuilder b = new StringBuilder("Java");

System.out.println(a.toString().equals(b.toString()));
```

Output

```text
true
```

---

## 40. What is the difference between `length()` and `capacity()`?

`length()` tells us how much text is currently stored.

`capacity()` tells us how much space the builder or buffer currently has for text before it needs more space.

```java
StringBuilder sb = new StringBuilder("Hello");

System.out.println(sb.length());
System.out.println(sb.capacity());
```

Output

```text
5
21
```

The initial capacity for this constructor is the text length plus `16`.

### Cross question — What happens when the capacity is full?

Java increases the capacity automatically so we can keep adding text.

### Cross question — What is the default capacity?

An empty StringBuilder or StringBuffer created with the no-argument constructor starts with a capacity of `16`.

```java
StringBuilder sb = new StringBuilder();

System.out.println(sb.capacity());
```

Output

```text
16
```

---

# Part 7 — CharSequence Interface

## 41. What is the CharSequence interface?

CharSequence is an interface used to represent a sequence of characters.

It gives us common methods to read text.

String, StringBuilder and StringBuffer all implement CharSequence.

```java
CharSequence text = "Hello";

System.out.println(text.length());
System.out.println(text.charAt(0));
```

Output

```text
5
H
```

---

## 42. Why do we use CharSequence?

We use CharSequence when we want a method to accept different kinds of text objects.

```java
class Demo {
    static void show(CharSequence text) {
        System.out.println(text.length());
    }

    public static void main(String[] args) {
        show("Java");
        show(new StringBuilder("Hello"));
        show(new StringBuffer("World"));
    }
}
```

Output

```text
4
5
5
```

Here, the same method accepts all three types.

---

## 43. What are the main methods of CharSequence?

The main methods include

- `length()` — returns the length.
- `charAt()` — returns a character at an index.
- `subSequence()` — returns part of the sequence.
- `toString()` — returns a String representation.

```java
CharSequence text = "Java";

System.out.println(text.subSequence(1, 3));
```

Output

```text
av
```

---

## 44. Is CharSequence immutable?

Not necessarily.

CharSequence provides methods for reading text, but the object behind it may be mutable.

For example, String is immutable, while StringBuilder can change.

```java
StringBuilder sb = new StringBuilder("Java");

CharSequence text = sb;

sb.append(" Notes");

System.out.println(text);
```

Output

```text
Java Notes
```

Here, `text` refers to the same StringBuilder object.

---

# Part 8 — String Interfaces

## 45. Which interfaces does the String class implement?

Three important interfaces are

- `Serializable`
- `Comparable<String>`
- `CharSequence`

### What is Serializable?

Serializable allows an object to support Java object serialization, such as saving its data as bytes.

### What is Comparable?

Comparable lets objects define their natural ordering through `compareTo()`.

For Strings, this compares their character values in order.

### What is CharSequence?

CharSequence provides common methods for reading a sequence of characters.

---

# Part 9 — Important Interview Cross Questions

## 46. Can we create a String without giving it a value?

We can declare a String variable without assigning a value.

```java
String name;
```

If it is a field, its default value is `null`.

If it is a local variable, we must assign a value before reading it.

---

## 47. What is the difference between `null`, an empty String and a space?

```java
String a = null;
String b = "";
String c = " ";
```

- `null` means the reference points to no object.
- `""` is a String with zero length.
- `" "` is a String containing one space.

---

## 48. Can we use a String as a switch value?

Yes. Java supports String values in a `switch` statement.

```java
String day = "Monday";

switch (day) {
    case "Monday":
        System.out.println("First working day");
        break;

    default:
        System.out.println("Another day");
}
```

Output

```text
First working day
```

---

## 49. Why is String commonly used as a HashMap key?

A String is immutable, so its content and hash code do not change after creation.

This helps the HashMap find the value using the same key.

---

## 50. What is the difference between `final String` and a normal String?

A normal String variable can be reassigned.

A final String variable can be assigned only once.

```java
String a = "Java";
a = "Python"; // Allowed

final String b = "Java";
// b = "Python"; // Compilation error
```

Both refer to immutable String objects.

---

## 51. What is the output of this program?

```java
String a = "Hello";
String b = "Hello";
String c = new String("Hello");

System.out.println(a == b);
System.out.println(a == c);
System.out.println(a.equals(c));
```

Output

```text
true
false
true
```

`a` and `b` share the pooled String.

`c` refers to a separate object with the same content.

---

## 52. What is the output of this program?

```java
String s = "Java";

s.concat(" World");

System.out.println(s);
```

Output

```text
Java
```

The result of `concat()` was not assigned to `s`.

To keep it, write

```java
s = s.concat(" World");
```

---

## 53. What is the output of this program?

```java
StringBuilder sb = new StringBuilder("Java");

sb.append(" World");

System.out.println(sb);
```

Output

```text
Java World
```

StringBuilder changes its own contents.

---

## 54. What is the output of this program?

```java
String a = "Ja" + "va";
String b = "Java";

System.out.println(a == b);
```

Output

```text
true
```

The compiler joins the constant text. Both variables refer to the same pooled String.

---

## 55. What is the output of this program?

```java
String a = "Ja";
String b = a + "va";
String c = "Java";

System.out.println(b == c);
System.out.println(b.equals(c));
```

Output

```text
false
true
```

The concatenation uses a non-final variable, so the result is a new String object.

The content is the same.

---

## 56. What is the output of this program?

```java
String s = "Hello";

s = s.replace('l', 'r');

System.out.println(s);
```

Output

```text
Herro
```

`replace()` returns the updated text, and we assign it to `s`.

---

# Part 10 — Small Coding Questions

## 57. How can we check whether a String is a palindrome?

A palindrome reads the same from both directions.

For example, `madam` and `level`.

```java
public class Main {
    public static void main(String[] args) {
        String s = "madam";

        String reversed = new StringBuilder(s)
                .reverse()
                .toString();

        if (s.equals(reversed)) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not Palindrome");
        }
    }
}
```

Output

```text
Palindrome
```

---

## 58. How can we count vowels in a String?

```java
public class Main {
    public static void main(String[] args) {
        String s = "Hello Java";
        int count = 0;

        s = s.toLowerCase();

        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);

            if ("aeiou".indexOf(ch) != -1) {
                count++;
            }
        }

        System.out.println(count);
    }
}
```

Output

```text
4
```

The vowels are `e`, `o`, `a` and `a`.

---

## 59. How can we remove spaces from a String?

We can use `replace()` to remove ordinary spaces.

```java
String s = "Hello Java";

String result = s.replace(" ", "");

System.out.println(result);
```

Output

```text
HelloJava
```

### Cross question — Does `trim()` remove spaces between words?

No. It removes characters from the beginning and end.

---

# Quick Interview Revision

| Question | Simple answer |
|---|---|
| What is String? | An object that represents text. |
| Is String primitive? | No. |
| Is String final? | Yes, we cannot extend it. |
| Is String immutable? | Yes, its contents cannot change. |
| Can we reassign a String variable? | Yes, unless the variable is final. |
| Why is String immutable? | It supports safe sharing, pooling and stable hashing. |
| What is String Pool? | A pool of shared String objects. |
| What does `new String()` do? | Creates a separate String object. |
| What does `intern()` do? | Returns the pooled String reference for the same content. |
| Can Strings be garbage collected? | Yes, when no longer reachable. |
| What does `==` compare? | Whether two references point to the same object. |
| What does `equals()` compare for String? | The text content. |
| What does `equalsIgnoreCase()` do? | Compares text while ignoring case differences. |
| What does `compareTo()` return? | A negative number, zero or a positive number. |
| What does `length()` return? | The String's length in UTF-16 units. |
| What does `charAt()` do? | Returns the character at an index. |
| What does `substring()` do? | Returns part of a String. |
| Is the end index included in `substring()`? | No. |
| What does `concat()` do? | Joins Strings. |
| What does `replace()` do? | Replaces matching characters or text. |
| What does `split()` do? | Breaks text into an array using a pattern. |
| What does `trim()` do? | Removes ordinary spaces and certain other characters from the ends. |
| What does `contains()` do? | Checks whether text is present. |
| What does `indexOf()` return if no match exists? | `-1`. |
| What is `String.valueOf()`? | Converts a value into a String. |
| What is `Integer.parseInt()`? | Converts valid integer text into an `int`. |
| What is StringBuilder? | A mutable class for building text. |
| Is StringBuilder thread-safe? | No, its operations are not synchronized. |
| What is StringBuffer? | A mutable class with synchronized operations. |
| Is StringBuffer thread-safe? | Its individual operations are synchronized. |
| Which is usually better for repeated changes in one thread? | StringBuilder. |
| What is `append()`? | Adds text at the end of a builder or buffer. |
| What is `reverse()`? | Reverses a builder or buffer's text. |
| What is capacity? | The available space for text before more space is needed. |
| What is CharSequence? | An interface for reading a sequence of characters. |
| Which classes implement CharSequence? | String, StringBuilder and StringBuffer are common examples. |
| Is CharSequence always immutable? | No. |
| What is `isEmpty()`? | Checks whether the length is zero. |
| What is `isBlank()`? | Checks whether text is empty or contains only whitespace. |
| Can a pooled String be garbage collected? | Yes, if it is no longer reachable. |
| Can we change a final String reference? | No, it cannot be reassigned. |

## Your Page 10 progress

You've covered the main interview concepts around

1. String and immutability
2. String Pool and memory
3. `==`, `equals()` and `compareTo()`
4. Common String methods
5. StringBuilder
6. StringBuffer
7. CharSequence
8. String interfaces
9. Output questions
10. Coding questions

**59 main questions plus cross questions.**

For interviews, focus first on immutability, the String Pool, `==` vs `equals()`, and String vs StringBuilder vs StringBuffer. Practice the output questions yourself before checking the answers.
