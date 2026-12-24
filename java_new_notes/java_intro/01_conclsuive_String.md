# Java String Interview Cheat Sheet

Short interview questions and clear answers for String, StringBuilder, StringBuffer and CharSequence. The answers are written for quick revision and speaking aloud.

## 1. String Basics

| Question | Simple answer |
|---|---|
| What is a String in Java? | A String is an object that represents text. |
| Is String a primitive type? | No. String is a class and a reference type. |
| Which package contains String? | `java.lang`. It is available without an import. |
| Is the String class final? | Yes. We cannot extend String. |
| How do we create a String? | Usually with a literal, such as `String s = "Java";`, or with `new String("Java")`. |
| Can we create a String from a char array? | Yes. Use `new String(charArray)`. |
| What is String immutability? | Once a String object is created, its text cannot be changed. |
| Can we reassign a String variable? | Yes, unless that variable is final. Reassignment makes it refer to another String. |
| Does `s.concat(" World")` change `s`? | No. It returns a String. Assign the result if you want to keep it. |
| Why is String immutable? | It allows safe sharing, stable hashing, pooling and predictable behavior. |
| Does immutable mean final? | No. String objects are immutable, but a variable holding a String can be reassigned. |
| Can we use String as a HashMap key? | Yes. Its content and hash code do not change after creation. |

## 2. String Pool and Object Identity

| Question | Simple answer |
|---|---|
| What is the String Pool? | A place where Java reuses String objects for literals and constant String values. |
| Why use the String Pool? | It saves memory by sharing equal pooled Strings. |
| Where are pooled Strings stored? | In modern Java implementations, pooled String objects are on the heap. |
| Can pooled Strings be garbage collected? | Yes, when they are no longer reachable. |
| What happens with two identical literals? | They normally refer to the same pooled String object. |
| What does `new String("Java")` do? | It creates a separate String object. The literal may also need a pooled object if it is not already present. |
| How many objects does `new String("Java")` create? | At least the new object. The literal's pooled object may already exist or may need to be created. |
| Which is usually preferred, a literal or `new String()`? | A literal. `new String()` usually creates an unnecessary separate object. |
| What does `intern()` do? | It returns the pooled String reference with the same content, adding it to the pool if needed. |
| What does `==` compare for two Strings? | Whether both references point to the same object. |
| What does `equals()` compare for two Strings? | Their text content. |
| Which should we use to compare String content? | `equals()`. |
| What does `equalsIgnoreCase()` do? | It compares the text while ignoring uppercase and lowercase differences. |
| What does `compareTo()` return? | A negative number, zero or a positive number, based on character order. |
| Is `compareTo()` case-sensitive? | Yes. Use `compareToIgnoreCase()` to ignore case. |
| What is the difference between `equals()` and `compareTo()`? | `equals()` returns true or false for content equality. `compareTo()` returns an integer for ordering. |
| What happens with `null.equals("Java")`? | It throws NullPointerException because there is no object to call the method on. |
| How can we safely compare two possibly null Strings? | Use `Objects.equals(a, b)` or call `equals()` on a known non-null value. |
| What is the output of `"Ja" + "va" == "Java"`? | Usually true because constant String concatenation is evaluated and interned. |
| What is the output of `String a = "Ja"; (a + "va") == "Java"`? | False for the reference comparison. The contents are equal, so `equals()` returns true. |
| What happens when a final compile-time constant String is concatenated? | The compiler can evaluate the concatenation as a constant, so the result may be pooled. |
| What is `"Java" + 10 + 20`? | `Java1020`, because evaluation goes left to right after reaching a String. |
| What is `"Java" + (10 + 20)`? | `Java30`, because the numbers are added inside the parentheses first. |

## 3. Common String Methods

| Method or question | Simple answer |
|---|---|
| What does `length()` return? | The number of UTF-16 code units in the String. |
| What does `charAt(index)` do? | Returns the UTF-16 char value at that zero-based index. |
| What happens if `charAt()` gets an invalid index? | It throws StringIndexOutOfBoundsException. |
| What does `substring(start, end)` do? | Returns part of the String. It includes start and excludes end. |
| What does `substring(start)` do? | Returns the part from start through the end. |
| What does `concat()` do? | Returns a String with another String joined to the end. |
| What does `replace()` do? | Returns a String with matching characters or literal text replaced. |
| What is the difference between `replace()` and `replaceAll()`? | `replace()` uses literal text or characters. `replaceAll()` treats its first argument as a regular expression. |
| What do `toUpperCase()` and `toLowerCase()` do? | They return a String with letters converted to upper or lower case. |
| Does a String method change the original String? | No. String is immutable. Save the returned result if needed. |
| What does `trim()` do? | Removes characters up to the space character from the beginning and end. |
| What does `strip()` do? | Removes Unicode whitespace from both ends. It is available from Java 11. |
| What do `stripLeading()` and `stripTrailing()` do? | Remove whitespace from the start or end respectively. They are available from Java 11. |
| What does `contains()` do? | Checks whether the text contains a given sequence. It is case-sensitive. |
| What do `startsWith()` and `endsWith()` do? | Check whether the String begins or ends with given text. |
| What do `indexOf()` and `lastIndexOf()` return? | The first or last matching index. They return -1 if there is no match. |
| What does `split()` do? | Splits a String into an array using a regular expression. |
| How do we split on a literal dot? | Use `split("\\.")` because dot has a special meaning in regular expressions. |
| What is the difference between `split(",")` and `split(",", -1)`? | The default removes trailing empty parts. A negative limit keeps them. |
| What does `String.join()` do? | Joins Strings using a separator. |
| What does `String.valueOf(value)` do? | Converts a value to a String. |
| How do we convert numeric text to an int? | Use `Integer.parseInt("123")`. |
| What happens if `Integer.parseInt()` gets invalid numeric text? | It throws NumberFormatException. |
| What is the difference between `isEmpty()` and `isBlank()`? | `isEmpty()` checks for zero length. `isBlank()` also returns true for whitespace-only text. `isBlank()` is available from Java 11. |
| What is the difference between `null`, `""` and `" "`? | Null means no object. `""` has zero characters. `" "` contains one space. |
| Does `contains()` check regular expressions? | No. It checks for the literal character sequence. |
| What does `matches(regex)` check? | Whether the entire String matches the regular expression. |
| What does `contentEquals()` do? | Compares String content with a CharSequence or StringBuffer. |
| What does `toCharArray()` do? | Copies the String's UTF-16 char values into a char array. |
| What does `getBytes(charset)` do? | Encodes the String into bytes using the specified character set. |
| What does `String.repeat(n)` do? | Returns the String repeated n times. Available from Java 11. |
| Can we use a String in a switch statement? | Yes. Java supports String values in switch statements. |

## 4. Unicode and Characters

| Question | Simple answer |
|---|---|
| What does Java use to represent String text? | UTF-16 code units. |
| What does `char` represent? | One 16-bit UTF-16 code unit. |
| What is a Unicode code point? | A number that identifies a Unicode character. |
| Why can one visible character use two `char` values? | Some Unicode characters need a pair of UTF-16 code units. |
| Why does `"😀".length()` return 2? | That emoji uses two UTF-16 code units. |
| How many code points does `"😀"` contain? | One. Use `codePointCount(0, s.length())` to count code points. |
| Can `charAt()` return a whole emoji? | Not necessarily. It returns one UTF-16 unit. Use code point methods for supplementary characters. |
| Does String length always equal the number of visible characters? | No. It counts UTF-16 units, which may differ from visible characters. |
| Does `reverse()` handle surrogate pairs? | StringBuilder and StringBuffer reverse keep valid surrogate pairs together. More complex visible characters can still involve multiple code points. |

## 5. StringBuilder and StringBuffer

| Question | Simple answer |
|---|---|
| What is StringBuilder? | A mutable character sequence for building or changing text. |
| What is StringBuffer? | A mutable character sequence with synchronized methods. |
| What is the difference between String and StringBuilder? | String is immutable. StringBuilder can change its contents. |
| Why use StringBuilder in a loop? | It avoids repeatedly creating intermediate Strings when building text. |
| Is StringBuilder thread-safe? | No. It does not synchronize its operations. |
| Is StringBuffer thread-safe? | Its individual methods are synchronized. A group of calls is not automatically one atomic operation. |
| Which should we usually use for one thread? | StringBuilder. |
| Which can we use when a shared buffer needs synchronized methods? | StringBuffer, though several related calls may still need extra synchronization. |
| Is StringBuilder always faster than StringBuffer? | Its lack of synchronization often makes it faster in single-threaded use. Actual speed depends on the work. |
| What does `append()` do? | Adds text to the end of the builder or buffer. |
| What does `insert()` do? | Adds text at a chosen index. |
| What do `delete()` and `deleteCharAt()` do? | `delete()` removes a range. `deleteCharAt()` removes one char at an index. |
| What does `replace(start, end, text)` do on a builder? | Replaces a range of characters. |
| What does `setCharAt()` do? | Changes one char at an index. |
| What does `reverse()` do? | Reverses the builder or buffer's contents. |
| What does `toString()` do on a builder? | Returns a String copy of its current contents. |
| If we change the builder after `toString()`, does the String change? | No. The returned String keeps the earlier text. |
| What is `length()` on a builder? | The number of characters currently stored. |
| What is `capacity()`? | The amount of space currently available before the internal storage needs to grow. |
| What is the default capacity of an empty StringBuilder? | 16. |
| What is the capacity after `new StringBuilder("Java")`? | Usually 20, the text length plus 16. |
| What happens when capacity is exceeded? | The builder expands its internal storage automatically. The exact growth strategy is an implementation detail. |
| What does `ensureCapacity(n)` do? | Ensures the capacity is at least n. |
| What does `trimToSize()` do? | Asks the builder to reduce capacity to its current length. |
| What does `setLength(n)` do? | Changes the current length. It can remove text or add null chars when extended. |
| Does each `append()` create a new StringBuilder? | No. It normally changes the same builder, though internal storage may grow. |
| What happens if we append null? | Appending a null String reference adds the text `"null"`. Some other null arguments can throw NullPointerException. |
| What is `StringBuilder("Java").append("8").reverse()`? | `8avaJ`. |
| Does StringBuilder compare content with `equals()`? | No. Its `equals()` is identity-based. Convert to String or compare with `compareTo()` when appropriate. |
| Can StringBuilder be used as a HashMap key? | It can, but it is usually a poor choice because it is mutable and equality is identity-based. Prefer String for content-based keys. |
| What happens if multiple threads modify one StringBuilder? | Its operations are not synchronized, so do not rely on the result. |
| Are all StringBuffer operations thread-safe as a group? | Individual methods synchronize, but a sequence of calls may need additional synchronization. |

## 6. CharSequence and String Interfaces

| Question | Simple answer |
|---|---|
| What is CharSequence? | An interface for working with a sequence of characters. |
| Which common classes implement CharSequence? | String, StringBuilder and StringBuffer. |
| Why accept CharSequence as a parameter? | One method can accept String, StringBuilder or StringBuffer. |
| Is CharSequence always immutable? | No. String is immutable, while StringBuilder and StringBuffer can change. |
| What are its common methods? | `length()`, `charAt()`, `subSequence()` and `toString()`. |
| What does `subSequence(start, end)` return? | A CharSequence for the selected range. The start is included and end excluded. |
| Which important interfaces does String implement? | Serializable, Comparable<String> and CharSequence. |
| What does Serializable mean? | The class supports Java object serialization. |
| What does Comparable mean? | The class provides a natural ordering through `compareTo()`. |

## 7. Tricky Output Questions

| Code or question | Answer |
|---|---|
| `String a="Java"; String b=new String("Java"); System.out.println(a==b);` | false. The references point to different objects. |
| `String a="Java"; String b=new String("Java"); System.out.println(a.equals(b));` | true. The text is equal. |
| `String a="Java"; String b="Java"; System.out.println(a==b);` | true. Identical literals share the pooled String. |
| `String a="Java"; String b=new String("Java").intern(); System.out.println(a==b);` | true. intern returns the pooled reference. |
| `String s="Java"; s.concat("8"); System.out.println(s);` | Java. The returned String was not assigned. |
| `String s="Java"; s=s.concat("8"); System.out.println(s);` | Java8. The returned String was assigned. |
| `System.out.println("Java" + 10 + 20);` | Java1020. Concatenation proceeds left to right. |
| `System.out.println("Java" + (10 + 20));` | Java30. Parentheses add the numbers first. |
| `System.out.println("Hello".substring(1,1));` | An empty String. The start and end indexes are equal. |
| `System.out.println("Java".indexOf("va")); System.out.println("Java".lastIndexOf("a"));` | 2, then 3. |
| `StringBuilder a=new StringBuilder("Java"); String s=a.toString(); a.append("8"); System.out.println(s);` | Java. The String is unchanged after it is created. |
| `StringBuilder a=new StringBuilder("Java"); StringBuilder b=new StringBuilder("Java"); System.out.println(a.equals(b));` | false. StringBuilder equality checks object identity. |
| `System.out.println("a.b.c".replace(".", "-"));` | a-b-c. replace treats the dot literally. |
| `System.out.println("a.b.c".replaceAll(".", "-"));` | Five hyphens. `replaceAll()` treats dot as a regex matching any character. |
| `System.out.println("Java,Python,".split(",").length);` | 2. Default split removes trailing empty elements. |
| `System.out.println("Java,Python,".split(",", -1).length);` | 3. Negative limit keeps trailing empty elements. |
| `String s=null; System.out.println("Java".equals(s));` | false. The equals call is on a non-null String. |
| `String s=null; System.out.println(s.equals("Java"));` | NullPointerException. |

## 8. Common String Coding Questions

| Interview question | Simple approach |
|---|---|
| How do you reverse a String? | Use `new StringBuilder(s).reverse().toString()`. For practice, also implement a loop. |
| How do you check a palindrome? | Reverse the text and compare with `equals()`. Decide whether case and spaces should matter. |
| How do you count vowels? | Loop through characters, convert to lowercase and check for a, e, i, o, u. |
| How do you remove spaces? | Use `replace(" ", "")` for ordinary spaces. Use a suitable whitespace pattern for broader whitespace. |
| How do you check whether a String contains only digits? | Check each character with `Character.isDigit()`, or use a regular expression for the whole String. |
| How do you check whether two Strings are anagrams? | Normalize as required, then compare character counts or sort both character arrays. |
| How do you find duplicate characters? | Count character occurrences with a map, then keep characters with counts above one. |
| How do you find the first non-repeated character? | Count occurrences, then scan the String in original order for count one. |
| How do you reverse each word? | Split into words, reverse each word, then join them with spaces. |
| How do you reverse the order of words? | Split into words, reverse the word order, and join them. |
| How do you count words? | Trim or strip the text, handle empty input, then split on one or more whitespace characters. |
| How do you check whether one String is a rotation of another? | Check equal lengths, then see whether the second String occurs in the first String concatenated with itself. |
| How do you remove duplicate characters and keep first occurrence order? | Track seen characters while scanning and append only unseen ones to a builder. |
| How do you compress repeated characters, like aaabbc to a3b2c1? | Scan consecutive groups and append each character with its group count. |
| How do you find the longest word? | Split into words and keep the longest by length. |
| How do you find the longest substring without repeating characters? | Use a sliding window and track the last seen position of each character. |
| How do you find the longest common prefix? | Start with one String as the prefix and shorten it until every String starts with it. |
| How do you check balanced parentheses? | Scan characters, push opening brackets and match each closing bracket with the latest opening one. |
| How do you convert an int to String? | Use `String.valueOf(number)` or `Integer.toString(number)`. |
| How do you convert a String to int? | Use `Integer.parseInt(text)` and handle invalid input if needed. |

## 9. Quick Comparison

| Type | Mutable? | Synchronized methods? | Usual use |
|---|---|---|---|
| String | No | Not needed for changing contents | Text that we do not modify |
| StringBuilder | Yes | No | Building text, usually within one thread |
| StringBuffer | Yes | Yes, individual methods | A shared buffer needing synchronized individual operations |

## 10. Important Reminders

- Use `equals()` to compare String contents.
- String methods return results. Assign the result when you want to keep a change.
- Use StringBuilder for repeated text building in ordinary single-threaded code.
- Use `volatile` or synchronization for shared thread data only when needed. StringBuffer synchronizes individual operations.
- String Pool behavior is useful to understand, but use `equals()` for content comparison.
- Java String length counts UTF-16 units. It may not equal the number of visible characters.
- StringBuilder capacity growth details can vary by implementation. Do not memorize a growth formula as a Java guarantee.
- StringBuilder and StringBuffer may differ in thread-safety guarantees, but neither makes a multi-step sequence automatically atomic.
- Some methods depend on Java version. `isBlank()`, `strip()` and `repeat()` require Java 11 or later.

## Official Java References

- [String API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html)
- [StringBuilder API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html)
- [StringBuffer API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuffer.html)
- [Java Language Specification on String literals and interning](https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.5)

