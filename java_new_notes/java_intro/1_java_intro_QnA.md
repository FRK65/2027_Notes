# Java Page 1 — Interview Questions and Answers

### Q1. What is Java?

Java is a high-level, object-oriented programming language developed at Sun Microsystems and publicly released in 1995. It is platform-independent, portable and supports automatic memory management and multithreading.

### Q2. What is WORA?

WORA stands for **Write Once, Run Anywhere**. It is a principle that allows Java code to be written once, compiled into bytecode and executed on different platforms with a compatible JVM.

### Q3. Why is Java platform-independent?

Java is platform-independent because its source code is compiled into bytecode. This bytecode can run on Windows, Linux, macOS and other platforms with a compatible JVM and the required dependencies.

### Q4. Core JAVA Features :

1.	**Platform Independence (WORA)**
2.	**Object-Oriented**
3.	**Automatic Memory Management (garbage collection)**
4.	**Concurrency (multi-threading)**
5.	**Dynamic (dynamic loading of classes)**
6.	**Simplicity (standard libraries simplify software development)**
7.	**Portability (compile once, run anywhere)**
8.	**High Performance (Just-In-Time (JIT))**
9.	**Exception Handling (robust system to capture and handle runtime errors)**
10.	**Networking Capabilities (simplifies network programming:)**
11.	**Integration with Other Languages ()**

### Q5. Java has remained popular for decades due to several key reasons:
-	**Platform Independence**
-	**Object-Oriented**
-	**Robust and Secure**
-	**Rich API and Libraries**
-	**Multi-threading**
-	**Community and Ecosystem**
-	**Cross-Platform Developmen**t

### Q6. Key Features of Java

-	**Simple and Easy to Learn**: 

-	**High Performance**: Java has a Just-In-Time (JIT) compiler in the JVM that improves performance 
by compiling bytecode into native machine code at runtime.

-	**Object-Oriented**: Everything in Java is an object, and it use concepts like 
inheritance, encapsulation, polymorphism, and abstraction.

-	**Distributed Computing**: Java provides APIs and libraries for building distributed 
applications, especially through RMI (Remote Method Invocation) and networking capabilities.

-	**Automatic Memory Management (Garbage Collection)**: Java handles memory allocation and 
deallocation automatically through its garbage collector, which reducing the risk of memory leaks.

-	**Multithreading**: Java allows you to write programs that can perform multiple tasks simultaneously 
using threads, enhancing performance and responsiveness.

-	**Security**: Java has strong security features, such as the sandbox model, cryptography libraries, 
and a robust API for authentication and authorization.

-	**Portability**: "Write once, run anywhere" is one of Java's most attractive features, 
as it can run on any platform with a compatible JVM.

-	**Exception Handling**: Java has a built-in exception handling mechanism to manage runtime errors, 
promoting robust and reliable programs.

### Q7. Working of Java

The working of Java can be broken down into several stages:
1.	**Writing Java Code**: The programmer writes Java source code in .java files using a text editor 
or an Integrated Development Environment (IDE).
2.	**Compiling the Code**: The Java source code is compiled by the Java compiler (javac) into bytecode. 
This bytecode is saved in .class files. Unlike native code, bytecode is not machine-specific.
3.	**Execution with JVM:** The Java bytecode is executed by the JVM. The JVM interprets the bytecode, 
or in some cases, uses Just-In-Time (JIT) compilation to convert the bytecode into machine code 
suitable for the host operating system.
4.	**Running the Application**: The application runs, and the JVM provides features like memory 
management, garbage collection, and exception handling during execution.

**Interpretation** is a straightforward, but slower, method of executing bytecode, 
where each instruction is handled one at a time.

**JIT Compilation** improves performance by converting frequently executed bytecode into highly 
optimized machine code during runtime, making it much faster after the initial compilation.

### Q8. Compilation and Bytecode Process

1.	**Source Code**: The developer writes the source code in .java files.
2.	**Compilation**: The javac compiler converts the .java files into bytecode, which is stored in 
.class files.
3.	**Bytecode**: The bytecode is platform-independent, meaning the same .class file can run on any 
system that has a JVM.
4.	**Execution**: The JVM interprets the bytecode and may perform JIT compilation 
(compile the bytecode into native code) for faster execution


**Bytecode** is an intermediate representation that is platform-independent and needs to be executed 
or compiled further (e.g., by a JVM or runtime) before it can be executed.
Platform-independent (can run on any machine with the appropriate interpreter or virtual machine). 
It is **Highly portable**, Needs to be interpreted or **JIT-compiled into machine code by a virtual machine**.
Generally **slower**, as it **requires interpretation or runtime compilation**

**Machine Code** is the low-level code that is directly executed by the CPU, 
specific to the architecture, and very efficient for execution. 
Platform-dependent (specific to CPU architecture). Can be directly executed by the CPU. 
**Not portable**. **Very fast**, as it is **executed directly by the CPU**.

### Q9. What is the difference between JDK, JRE and JVM?

- **JDK (Java Development Kit)** provides tools to [ develop, compile and run ] Java programs.
- **JRE (Java Runtime Environment)** provides the JVM and libraries needed to run Java programs.
- **JVM (Java Virtual Machine)** executes Java bytecode and provides runtime services such as memory management.

Modern JDKs generally include the runtime components without requiring a separate JRE installation.

### Q10. What is bytecode?

Bytecode is an intermediate instruction format generated by the Java compiler. It is typically stored in `.class` files and executed by the JVM. It is platform-independent because it is designed for the JVM rather than a specific processor.

### Q11. How does a Java program execute?

First, the programmer writes Java source code in a `.java` file. The Java compiler (`javac`) compiles it into bytecode stored in a `.class` file. The JVM loads the classes and executes the bytecode using techniques such as interpretation and JIT compilation.

**Example**

```text
Hello.java
    ↓ javac
Hello.class (Bytecode)
    ↓ JVM
Program execution
```

### Q12. Is Java compiled or interpreted?

Java uses both compilation and interpretation in a typical (general) JVM implementation. The Java compiler converts source code into bytecode. And The JVM can interpret this bytecode and use a JIT compiler to convert frequently executed code into native machine code.

### Q13. What is JIT?

JIT stands for **Just-In-Time compiler**. (As we know java compiler compiles the java source code .java into bytecode .class) After this JIT compiles bytecode into native machine code during program execution. And This can improve performance by reducing repeated interpretation and by optimizing frequently executed code.

### Q14. Is Java purely object-oriented?

No, Java is not purely object-oriented because it supports primitive data types such as `int`, `char`, `double` and `boolean`.

Java supports the four main object-oriented principles, which are encapsulation, inheritance, polymorphism and abstraction.

### Q15. What is garbage collection?

Garbage collection is an automatic memory management process in Java. The garbage collector reclaims heap memory occupied by objects that are no longer reachable by the running program.

This reduces the need for programmers to manually manage object memory.

### Q16. Can Java have memory leaks?

Yes, Java can have memory leaks even though it supports garbage collection.

A memory leak can occur when a program continuesly hold the references to the objects that no longer needed. Because those objects remains reachable, the garbage collector cannot reclaim their memory.

### Q17. What is a class loader?

A class loader is responsible for loading class definitions into the JVM. It can locate class data from files, JAR files or other configured sources.

The commonly used built-in class loaders are

- **Bootstrap Class Loader** loads essential runtime classes.
- **Platform Class Loader** loads many Java platform classes.
- **Application Class Loader** loads application classes.

Before Java 9, the standard loader arrangement included the Extension Class Loader. Java 9 replaced it with the Platform Class Loader.

### Q18. What is the difference between Java and C++?

1.	**Memory Management** (Automatic vs Manual)
2.	**Platform Independence** (yes vs No)
3.	**Performance** (slow bytecode vs fast machine code)
4.	**Syntax** (simple vs complex due to pointer)
5.	**Multithreading** (Built-in support (through Thread class) vs Multithreading via libraries)
6.	**Compilation** (Source code → Bytecode → JVM vs Source code → Machine code)
7.	**Runtime Support** ( Requires JVM to run vs Requires OS-specific runtime)
8.	**Inheritance** ( Single inheritance (through classes) + interfaces vs Supports multiple inheritance through classes)

C++ provides manual memory management, where programmer explicitly allocate and de-allocate memory 
using pointers, giving more control but also increasing complexity.
on the other hand, JAVA handles memory management automatically through garbage collection, 
which make it easier for developers but with less control.

C++ is platform-dependent and compiled source code to directly machine code, 
while Java is platform-independent and compiled source code to bytecode, 
which runs on any system with a JVM.

C++ supports both procedural and object-oriented programming, while Java is strictly object-oriented.

Additionally, C++ allows multiple inheritance and direct memory manipulation, 
whereas Java avoids pointers and multiple inheritance (using interfaces instead).

### Q19. Why is the JVM platform-dependent?

Think of Java bytecode as a common language. The JVM helps your computer to execute it.

Windows and Linux work differently, so each needs a dedicated JVM built for that particular OS-system.

```text
       Same Java bytecode
              |
       -------+-------
       |             |
  Windows JVM     Linux JVM
       |             |
    Windows         Linux
```

For example, you compile source code `Hello.java` into ByteCode `Hello.class` . That same file can run on Windows and Linux using their respective compatible JVMs.

**Easy interview answer**

The JVM is platform-dependent because each JVM is built for a particular operating system and processor architecture. 
Java bytecode can run on different platforms using the appropriate JVM.

**Remember**

- Java bytecode is platform-independent.
- JVM is Not  platform-independent While its platform-dependent.

### Q20. Can a newer Java class file run on an older JVM?

Generally, No. A Java class file contains a version number. If the JVM does not support that version, it throws `UnsupportedClassVersionError`.

For example, a class file targeting Java 21 cannot normally run on a Java 17 JVM.

A compatible compiler can target Java 17 using

```text
javac --release 17 Hello.java
```

---
