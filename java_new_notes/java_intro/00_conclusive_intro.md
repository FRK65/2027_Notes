# Java Quick Interview Revision

Short questions and answers for revision, from Java fundamentals through inner classes. Read the question, answer aloud, then check the answer. Each section is a study page or topic.

## Page 1 — Java Fundamentals

| Question | Simple answer |
|---|---|
| What is Java? | Java is a high-level, object-oriented programming language designed to be platform-independent. |
| What is WORA? | WORA is a principle that allows Java code to be written once and run on any device or operating system without modification. |
| Why is Java platform-independent? | The javac compiler produces the bytecode that can run on compatible JVMs on different systems. |
| Why is the JVM platform-dependent? | Each JVM is built for a particular operating system and processor architecture. |
| What is JDK? | Java Development Kit. It provides tools to compile and run Java programs. |
| What is JRE? | Java Runtime Environment. It provides the JVM and libraries needed to run Java programs. Modern JDKs include runtime components. |
| What is JVM? | Java Virtual Machine. It runs bytecode and manages runtime tasks such as object memory. |
| What is source code? | The Java code we write in a `.java` file. |
| What is bytecode? | JVM instructions usually stored in a `.class` file. |
| What is machine code? | Instructions a processor can execute directly. Machine Code is the low-level code that is directly executed by the CPU. Platform-dependent (specific to CPU architecture). Can be directly executed by the CPU. Not portable. Very fast, as it is executed directly by the CPU. |
| What does `javac` do? | It compiles Java source code into class files. |
| What does `java Hello` do? | The Java launcher starts the runtime, which loads the class and invokes its eligible main method. |
| How does a Java program run? | Write `Hello.java`, compile with `javac Hello.java`, then run with `java Hello`. |
| Is Java compiled or interpreted? |  The Java compiler converts source code into bytecode. And The JVM can interpret this bytecode and use a JIT compiler to convert frequently executed code into native machine code. |
| What is JIT? | Just-In-Time compilation turns bytecode into native machine code while the program runs. |
| What is a class loader? | It loads class definitions into the JVM. |
| What are the common built-in class loaders? | **Bootstrap, Platform and Application.** Older Java used an Extension loader. |
| What is garbage collection? | The JVM reclaims heap memory used by objects that are no longer reachable. |
| Can Java have memory leaks? | Yes. Un-needed objects can remain reachable through references. |
| What is the heap? | The memory area where objects and arrays are generally stored. |
| What is a Java stack? | Each thread has a stack that holds frames for its method calls. |
| Is Java purely object-oriented? | No. It also has primitive types such as `int` and `boolean`. |
| How is Java different from C++? | Java typically runs bytecode on a JVM and uses garbage collection. C++ typically compiles to native machine code and supports RAII and manual memory management. |
| Can newer class files run on an older JVM? | Only if the JVM supports their class-file version. Otherwise it can throw `UnsupportedClassVersionError`. |
| How do we check Java versions? | Run `java -version` and `javac -version`. |

## Page 2 — Classes, Objects and Main

| Question | Simple answer |
|---|---|
| What is a class? | A class is a blueprint that defines the structure and behavior of objects.  |
| What is an object? | An instance of a class. |
| What is the state of an object? | The current values of its fields. |
| What is the behaviour of an object? | The actions it performs through methods. |
| What is `new Car()`? | It creates a Car object and calls its constructor. |
| What is `main`? | The usual entry method of a Java application. |
| What does `public` mean in traditional main? | It allows the launcher to access the method. |
| What does `static` mean in traditional main? | The method can run without creating an object of the class. |
| What does `void` mean? | The method returns no value. |
| What is `String[] args`? | An array of strings containing command-line arguments. |
| Can we rename `args`? | Yes. It is a parameter name. |
| Can we leave `args` unused? | Yes. |
| Can we use `String... args`? | Yes. It works for traditional main too. |
| Can a class have no main method? | Yes. The class can be used by other classes. |
| Can an abstract class have a static main? | Yes. abstract class can not be instantiated directly (with new keyword), it designed to be inherited by other subclasses. A static method does not need an object. |
| Can a final class have a main method? | Yes. |
| What if we rename main to main1? | That method is not an entry point. |
| Must main always be public and static? | Traditional main uses both. Java 25 also supports eligible instance and no-argument main methods. |

## Page 3 — Data Members, Types, Wrappers and Casting

| Question | Simple answer |
|---|---|
| What is a data member? | A field declared in a class that stores data. |
| What is a method? | A block of code that performs a task. |
| What is an instance field? | A field is declared as class data member. Each object has its own value for its data member |
| What is a static field? | A field shared by the class rather than stored separately for each object. |
| What is a data type? | It tells Java what kind of value a variable can hold. |
| What are the 8 primitive types? | `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`. |
| What is a reference type? | A type whose variables holds 'references to objects' or null. |
| What is `null`? | A reference that points to no object. |
| Can a primitive be null? | No. A wrapper reference can be null. |
| What are default field values? | Numbers get zero, boolean gets false, char gets `'\u0000'` and references get null. |
| Do local variables get default values? | No. Assign a value before reading them else we got compile error |
| What is a wrapper class? | The Object form of a primitive type. |
| What are the 8 wrappers? | Byte, Short, Integer, Long, Float, Double, Character, Boolean. |
| Why use wrappers? | Collections such as ArrayList and other needs reference types, and wrappers class provide useful methods. |
| What is autoboxing? | Java automatically converts a primitive to its wrapper, as in `Integer x = 10` (small int to Big Integer))|
| What is unboxing? | Java gets the primitive value from a wrapper, as in `int y = x`. (Big Integer to small int)|
| What if we unbox null? | Java throws NullPointerException. |
| What is parseInt vs valueOf? | Integer.parseInt returns an small int; Integer.valueOf returns an Integer. |
| What is widening? | An allowed conversion such as int to double, usually done automatically. |
| Can widening lose precision? | Yes, for example int to float. |
| What is narrowing? | Converting to a type that may lose information, often using a cast. |
| What does (int) 10.99 produce? | 10. The fractional part is removed. |
| Can boolean be cast to int? | No. |
| What is upcasting? | Using a parent type reference for a child object. Parent p = new Child(); |
| What is downcasting? | Casting a reference to a child type. An incompatible object can cause ClassCastException. Child ch = (Child) new Papa() |

## Page 4 — Constructors, this, super and Access

| Question | Simple answer |
|---|---|
| What is a constructor? | A constructor is a special method used to initialize objects. It is called when an object is created. |
| What are its properties? | Same name as the class name, no return type, and it runs during object creation when object created using new keyword |
| What if we write void before the class name? | It becomes a method, not a constructor. |
| What is a no-argument constructor? | A constructor that takes no arguments. |
| What is a default constructor? | The constructor that Java provides when we dont write constructor. |
| Does Java provide a default constructor if we write one? | No. |
| What is a parameterized constructor? | A constructor that takes values as arguments. |
| What is constructor overloading? | Having one or more constructors with different parameter lists in one class. |
| Can a constructor be static, final or abstract? | No. |
| Does Java have destructors? | Java has garbage collection for memory and no C++ style destructor. |
| What is finalize()? | An old cleanup method. It is unreliable and deprecated for removal. |
| What is this? | The current object. |
| Why use this.name = name? | It assigns the parameter to the current object's field. |
| What is this()? | A call to another constructor in the same class. |
| What is super? | It lets us access accessible parent class members. If child and parent class have same name data memeber so we called them as "super.color" and "this.color"|
| What is super()? | A call to a parent class constructor. |
| What is constructor chaining? | One constructor calls another using this() or super(). |
| Can this() and super() both be called directly in one constructor? | No. Only one direct constructor call is allowed. |
| What if we write neither this() nor super()? | Java normally adds super(). The parent needs an accessible no-argument constructor. |
| Must this() or super() be first? | Traditionally yes. Java 25 allows certain statements before the call under restrictions. |
| Are constructors inherited? | No. |
| Can an abstract class have a constructor? | Yes abstract class can have constructor. It runs during creation of a subclass object. |
| What are access modifiers? | They control where a class or member can be accessed. |
| What is public? | Accessible from other classes when the declaring class is accessible. |
| What is private? | Accessible within the declaring class and its enclosing or nested class group. |
| What is protected? | Accessible in the same package and by subclasses under Java's access rules. |
| What is default access? | With no access modifier, a member is accessible in the same package. |
| Is default an access keyword we write? | No. We leave out the modifier. |
| What does synchronized do? | It uses a lock so only one thread at a time can hold that lock. |
| What does volatile do? | volatile is a keyword used with variables in multithreading to ensure that changes made by one thread are visible to other threads. |
| What does transient do? | transient is a keyword used to prevent a variable from being serialized. It skips a field during default Java object serialization. |

## Page 5 — Static

| Question | Simple answer |
|---|---|
| What is static? | The static keyword in Java used to define class-level members (variables, methods, blocks, etc.) that are shared by all instances of the class rather than tied to individual objects. |
| What is a static variable? | A static variable is shared by all instances of the class. It is initialized only once when the class is loaded into memory and is common for all objects of that class. |
| How should we access a static variable? | Use the class name, such as Student.college. |
| What is a static method? | A method we can call using the class name without creating an object. |
| Can a static method access instance fields directly? | No. It needs an object. |
| Can an instance method access static fields? | Yes. |
| Can we use this in a static method? | No. There is no current object. |
| Can static methods be overridden? | No, static methods cannot be overridden because they are bound to the class rather than to an instance of the class. When you declare a static method in a subclass with the same signature as a static method in the superclass, it is considered method hiding (not overriding). |
| Can static methods be overloaded? | Yes, with different parameter lists. |
| What is a static block? | Code that runs once when the class is initialized. |
| Can we have multiple static blocks? | Yes. They run in source order during initialization. |
| What is a static nested class? | A static nested class is not associated with an instance of the outer class. It can only access static members of the outer class. |
| Can a top-level class be static? | No. |
| Can an abstract nested class be static? | Yes. |
| Can an interface have static methods? | Yes. |
| Can static and final be used together? | Yes. A static final field is shared and can be assigned once. |
| Can static and volatile be used together? | Yes. Threads reading the field can see its updates. |
| Can a static variable be assigned in a constructor? | Yes, but each constructor call may change the shared value. |
| Can a constructor be static? | No. |
| Is static count++ safe across threads? | No. Shared updates need suitable synchronization or atomic operations. |

## Page 6 — Final

| Question | Simple answer |
|---|---|
| What is final? | The final keyword in Java ensures immutability and prevents modification in various contexts (variables, methods, classes). |
| What is a final variable? | A variable that can be assigned only once. |
| Can a final instance field be set in a constructor? | Yes, if it has not already been assigned. |
| Can final references change objects? | A final reference cannot be reassigned, but a mutable object can still change. If a reference type variable is declared final, the reference itself cannot be changed to point to another object, but the object that the reference points to can still be modified (if mutable). |
| Can we change elements of a final array? | Yes! In Java, we can change the elements of a final array, but we cannot assign a new array to that variable. |
| What is a final method? | A final method cannot be overridden by subclasses.It Prevent Method Overriding |
| Can we overload a final method? | Yes, with different parameters. |
| What is a final class? | A final class cannot be subclassed. This is useful when you want to prevent inheritance for security or design reasons. A class that cannot be extended. |
| Can we create a final class object? | Yes. |
| Example of final class | The String class is final, so we cannot extend it. It belongs to the java.lang package, so we do not need to import it. |
| Can an abstract class be final? | No. because abstract classes are made for subclass/inheritance so No. |
| Can an interface be final? | No. Interface is like abstract class so No|
| Can an interface default method be final? |  No! In Java, an interface default method cannot be declared final. |
| What is static final? | A shared field that can be assigned once. |
| Can final and volatile be used on the same field? | No. Java does not allow a field to be declared both final and volatile. A final field cannot be reassigned after initialization, whereas volatile is intended for fields whose values may be updated and whose changes must be visible across threads. |
| Can final and transient be used together? | Yes. The field is skipped in default serialization. |
| Can a method be final and synchronized? | Yes. It cannot be overridden and uses a lock. |
| Does final make an object thread safe? | Not by itself. The object's data may still change. |
| Can a constructor be final? | No, a constructor cannot be declared final in Java because constructors are not inherited and cannot be overridden. The final keyword is used to prevent method overriding, so it does not apply to constructors. |
| What is final vs finally vs finalize()? | Final limits changes, finally is a cleanup block, and finalize() is an old cleanup method. **final** is a keyword used to restrict modification of variables, overriding of methods, and inheritance of classes. **finall**y is a block used in exception handling that generally executes whether an exception occurs or not. **finalize()** is a deprecated method associated with garbage collection that was intended to run before an object was reclaimed.
|



## Page 7 — Volatile

| Question | Simple answer |
|---|---|
| What is volatile? | Volatile keyword is Used for variables that can be modified by multiple threads simultaneously. It ensures that the most up-to-date value is always used. |
| When should we use volatile? | The volatile keyword in Java is used primarily in multithreading to ensure that changes to a variable are visible to all threads. It guarantees that when one thread modifies the value of a volatile variable, the updated value is immediately visible to all other threads. |
| Can volatile be used with static? | Yes. |
| Can volatile be used with final? | No, not on the same field. |
| Can volatile be used with transient? | Yes. |
| Can volatile be used on methods or classes? | No. It applies to only fields. we can not apply volatile to methods, blocks and classes. |
| Can a local variable be volatile? | No. |
| What does atomic mean? | An operation happens as one individual action. |
| Are reads and writes of a volatile field atomic? | Yes. |
| Is volatile count++ atomic? | No. It reads, adds and writes in separate steps. |
| What can we use for safe increments? | Synchronization or an atomic class such as AtomicInteger. |
| Does volatile lock a field? | No. |
| What is volatile vs synchronized? | Volatile provides visibility. Synchronized uses a lock and also provides visibility. |
| Do we always need volatile with synchronized? | No. Using the same lock for all reads and writes provides visibility. |
| Can a reference be volatile? | Yes. Threads can see changes to the reference. |
| Does a volatile reference make its object thread safe? | No. Later changes to the object's fields need suitable coordination. |
| Does volatile on an array make elements volatile? | No. It applies to the array reference. |
| Does volatile make an ArrayList thread safe? | No. It applies to the reference, not list operations. |
| Does volatile always read directly from main memory? | Java guarantees visibility through its memory rules. The hardware implementation can vary. |

## Page 8 — Transient and Serialization

| Question | Simple answer |
|---|---|
| What is transient? | A field modifier that skips the field during default Java serialization. |
| What is serialization? | Turning an object's data into bytes for storage or transfer. |
| What is deserialization? | Reading saved bytes to recreate an object. |
| How do we support Java serialization? | Implement the Serializable interface. |
| What happens to a transient field after deserialization? | It normally gets its default value, such as 0 or null. |
| Does the serializable class constructor run on default deserialization? | No. Its field initializers do not run either. |
| Why use transient? | To skip fields we do not need to save, such as recalculable data. |
| Can transient be used on methods or classes? | No. It applies to only fields. |
| Can local variables be transient? | No. |
| Can static and transient be used together? | Yes, but static fields are already skipped by default. |
| Can transient and volatile be used together? | Yes. One affects serialization and the other visibility. |
| Can transient and final be used together? | Yes. The field is skipped and normally gets its default value when read back. |
| Can transient and synchronized be used together? | In one class, yes. Synchronized applies to methods or blocks, not fields. |
| Can we save a transient field manually? | Yes, using custom serialization code such as writeObject and readObject. |
| What is serialVersionUID? | A value used to check class compatibility when reading serialized objects. |
| Can class changes break deserialization? | Yes. Incompatible changes can cause InvalidClassException. |
| Does transient skip all fields of a nested object? | It skips the field it marks. Other reachable serializable objects follow their own field rules. |

## Page 9 — Inner and Outer Classes

| Question | Simple answer |
|---|---|
| What is an outer class? | A class that contains another class. |
| What is an inner class? | A nested class that is not static. |
| What is a static nested class? | A nested class that needs no outer object. |
| What kinds of nested classes do we commonly study? | Member inner, static nested, local and anonymous classes. |
| How do we create a member inner object? | First create an outer object, then use outer.new Inner(). |
| How do we create a static nested object? | Use new Outer.Inner(). |
| Can an inner class access private outer members? | Yes. |
| Can a static nested class access outer instance fields? | It needs an outer object to access them. |
| Can a static nested class access private outer fields? | Yes, with an outer object for instance fields. |
| Does creating another inner object create another outer object? | No. It can use the same outer object. |
| Can an inner class have a constructor? | Yes. |
| Can a non-static inner class have static members? | Yes, from Java 16 onwards. Earlier versions had restrictions. |
| What is a local inner class? | A class declared inside a method or block. |
| What is an effectively final variable? | A local variable that is not reassigned after it gets its value. |
| Which local variables can an inner class capture? | Final or effectively final ones that are definitely assigned. |
| Can we change an object through a captured reference? | Yes, if the object allows it and the reference is not reassigned. |
| What is an anonymous inner class? | A class without a name, created in one expression. |
| Can an anonymous class have a named constructor? | No. It can use an initializer block. |
| Can an anonymous class implement an interface? | Yes. |
| Can an inner class extend a class or implement an interface? | Yes. |
| What is the difference between a local and anonymous class? | A local class has a name within its scope. An anonymous class has no name. |
| What does this mean inside an inner class? | The current inner object. |
| How do we refer to the outer object? | Use Outer.this from an eligible inner context. |
| What does super refer to inside an inner class? | The parent class of the inner class. |
| Can a member interface be non-static? | No. A member interface is implicitly static. |
| Can an inner class keep the outer object alive? | Yes, if it holds a reference to that object. |
| Can serialization fail for an inner object? | Yes, if default serialization includes a non-serializable outer object. |
| When can a lambda replace an anonymous class? | When providing an implementation of a functional interface. |

## Quick coding checks

- Explain what happens in `Integer x = 10; int y = x;`.
- Predict what happens when a final array element changes.
- Explain why two threads can lose an update with volatile count++.
- Predict the value of a transient int after default deserialization.
- Create one Outer object and two non-static Inner objects.
- Explain the difference between this(), super() and Outer.this.

## Revision tip

For each question, try answering without looking. Revisit the ones you miss and write a small Java example when the answer feels unclear.

