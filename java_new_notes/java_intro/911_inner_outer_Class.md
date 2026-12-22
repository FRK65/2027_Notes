
# Part 1 — Outer Class and Inner Class

## 1. What is an Outer Class in Java?

An outer class is a class that contains another class inside it.

The outer class can have its own variables, methods, constructors and nested classes.

```java
class Outer {
    int num = 10;

    void show() {
        System.out.println("Outer class");
    }

    class Inner {
        void display() {
            System.out.println("Inner class");
        }
    }
}
```

Here, `Outer` is the outer class because it contains the `Inner` class.

---

## 2. What is an Inner Class in Java?

An inner class is a class defined inside another class.

A non-static inner class can access the variables and methods of its outer class, even if they are private.

```java
class Outer {
    private int num = 10;

    class Inner {
        void display() {
            System.out.println(num);
        }
    }
}
```

Here, the `Inner` class can access the private variable `num` of the `Outer` class.

**Output when we call `display()`**

```text
10
```

### Cross question — Why do we use inner classes?

We use inner classes when one class is closely related to another class.

They help us keep related code together and hide implementation details that other classes do not need to use.

For example, a `Bank` class can have an inner class called `Account` if the account logic is closely related to the bank.

---

## 3. What are the types of nested classes in Java?

We commonly study four types.

1. **Non-static Inner Class** — a class inside another class that is linked to an outer object.
2. **Static Nested Class** — a class inside another class that does not need an outer object.
3. **Local Inner Class** — a class declared inside a method or block.
4. **Anonymous Inner Class** — a class without a name that we define and create in one expression.

A static nested class is technically a nested class, while the other three are forms of inner classes.

---

# Part 2 — Non-static Inner Class

## 4. What is a non-static inner class?

A non-static inner class is a class declared inside another class without using `static`.

It is linked to an object of the outer class.

It can access both static and non-static members of the outer class, including private members.

```java
class Outer {
    private int num = 10;
    static int value = 20;

    class Inner {
        void show() {
            System.out.println(num);
            System.out.println(value);
        }
    }
}
```

Here, `Inner` can access both `num` and `value`.

## 5. How do we create an object of a non-static inner class?

First, we need an object of the outer class.

Then we use that object to create an object of the inner class.

```java
class Outer {
    int num = 10;

    class Inner {
        void show() {
            System.out.println(num);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer outer = new Outer();

        Outer.Inner inner = outer.new Inner();

        inner.show();
    }
}
```

**Output**

```text
10
```

Here,

- `new Outer()` creates the outer object.
- `outer.new Inner()` creates an inner object linked to that outer object.
- `inner.show()` calls the inner class method.

### Cross question — Can we create a non-static member inner class object without an outer object?

No. A non-static member inner class needs an outer object.

If we are already inside an instance method of the outer class, we can simply write `new Inner()` because the current outer object is available.

---

## 6. Can a non-static inner class access private members of the outer class?

Yes. A non-static inner class can access private members of its outer class.

```java
class Bank {
    private int balance = 5000;

    class Account {
        void showBalance() {
            System.out.println(balance);
        }
    }

    public static void main(String[] args) {
        Bank bank = new Bank();
        Bank.Account account = bank.new Account();

        account.showBalance();
    }
}
```

**Output**

```text
5000
```

Here, `Account` can access the private variable `balance`.

### Cross question — Can the outer class access private members of the inner class?

Yes. The outer class can access private members of its inner class too.

However, it needs an inner object to access the inner object's instance variables.

---

## 7. Can a non-static inner class have static variables and methods?

Yes, in Java 16 and later.

Before Java 16, an inner class could only declare static members that were constant variables.

```java
class Outer {
    class Inner {
        static int count = 10;

        static void show() {
            System.out.println(count);
        }
    }
}
```

This is valid in Java 16 and later.

[Oracle Java specification](https://docs.oracle.com/javase/specs/jls/se16/html/jls-8.html)

---

## 8. Which constructor runs first, the outer class constructor or the inner class constructor?

When we create an inner object using an existing outer object, the outer object has already been created.

The inner constructor runs when we create the inner object.

```java
class Outer {
    Outer() {
        System.out.println("Outer constructor");
    }

    class Inner {
        Inner() {
            System.out.println("Inner constructor");
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer outer = new Outer();

        Outer.Inner inner = outer.new Inner();
    }
}
```

**Output**

```text
Outer constructor
Inner constructor
```

### Cross question — Does the outer constructor run every time we create an inner object?

No. We can create multiple inner objects using the same outer object.

```java
Outer outer = new Outer();

Outer.Inner i1 = outer.new Inner();
Outer.Inner i2 = outer.new Inner();
```

**Output**

```text
Outer constructor
Inner constructor
Inner constructor
```

The outer constructor runs once because we created only one outer object.

---

# Part 3 — Static Nested Class

## 9. What is a static nested class in Java?

A static nested class is a class declared inside another class using the `static` keyword.

It does not need an object of the outer class to create its object.

It can directly access static members of the outer class.

```java
class Outer {
    static int num = 10;

    static class Inner {
        void show() {
            System.out.println(num);
        }
    }
}
```

Here, `Inner` is a static nested class.

---

## 10. How do we create an object of a static nested class?

We use the outer class name and the nested class name.

We do not need to create an outer object.

```java
class Outer {
    static class Inner {
        void show() {
            System.out.println("Inside static class");
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer.Inner inner = new Outer.Inner();

        inner.show();
    }
}
```

**Output**

```text
Inside static class
```

Here, `new Outer.Inner()` creates the inner object without creating an `Outer` object.

---

## 11. Can a static nested class access non-static variables of the outer class?

It cannot directly access non-static variables of the outer class.

This is because a static nested class does not have an associated outer object.

If we want to access a non-static variable, we need an outer object.

```java
class Outer {
    static int a = 10;
    int b = 20;

    static class Inner {
        void show() {
            System.out.println(a);

            Outer outer = new Outer();
            System.out.println(outer.b);
        }
    }
}
```

**Output when we call `show()`**

```text
10
20
```

Here, `a` is accessed directly because it is static.

We create an `Outer` object to access `b` because it is non-static.

### Cross question — Can a static nested class access private members of the outer class?

Yes. It can access private static members directly.

It can also access private instance members if it has a reference to an outer object.

```java
class Outer {
    private static int a = 10;
    private int b = 20;

    static class Inner {
        void show() {
            System.out.println(a);

            Outer outer = new Outer();
            System.out.println(outer.b);
        }
    }
}
```

Here, both variables are private, but the nested class can access them.

---

## 12. What is the difference between a non-static inner class and a static nested class?

| Non-static inner class | Static nested class |
|---|---|
| Declared without `static` | Declared using `static` |
| Needs an outer object | Does not need an outer object |
| Can directly access outer instance variables | Needs an outer object to access outer instance variables |
| Can access outer static variables | Can access outer static variables |
| Created using `outer.new Inner()` | Created using `new Outer.Inner()` |

### Cross question — Which one should we use?

We should use a non-static inner class when it needs to work with a particular outer object.

We should use a static nested class when it is related to the outer class but does not need a particular outer object.

---

## 13. Does a non-static inner class use more memory?

A non-static member inner class is linked to an outer object. This usually means it keeps a reference to that object.

A static nested class does not need that reference.

So a non-static inner class can have some extra memory cost.

### Cross question — Can an inner object keep an outer object alive?

Yes. If the inner object still holds a reference to the outer object, the outer object can remain reachable.

This can matter when an inner object is used for a long time.

---

# Part 4 — Local Inner Class

## 14. What is a local inner class in Java?

A local inner class is a class declared inside a method or block.

We can use its name within the block where it is declared.

```java
class Outer {
    void show() {
        int num = 5;

        class LocalInner {
            void display() {
                System.out.println(num);
            }
        }

        LocalInner inner = new LocalInner();
        inner.display();
    }
}

public class Main {
    public static void main(String[] args) {
        Outer outer = new Outer();
        outer.show();
    }
}
```

**Output**

```text
5
```

Here, `LocalInner` is declared inside the `show()` method.

---

## 15. Can a local inner class access local variables of a method?

Yes. A local inner class can access local variables if they are `final` or effectively final.

```java
class Outer {
    void show() {
        final int num = 10;

        class Inner {
            void display() {
                System.out.println(num);
            }
        }

        new Inner().display();
    }
}
```

**Output**

```text
10
```

Here, the inner class can access `num` because it is final.

---

## 16. What is an effectively final variable?

An effectively final variable is a variable that we do not declare as `final`, but we do not change its value after it is assigned.

```java
int num = 10;
```

Here, `num` is effectively final if we do not assign another value to it.

```java
class Outer {
    void show() {
        int num = 10;

        class Inner {
            void display() {
                System.out.println(num);
            }
        }

        new Inner().display();
    }
}
```

This works because `num` is effectively final.

### Cross question — What happens if we change the local variable?

If we reassign the variable, it is no longer effectively final.

```java
class Outer {
    void show() {
        int num = 10;
        num = 20;

        class Inner {
            void display() {
                // System.out.println(num);
                // Compilation error
            }
        }
    }
}
```

Java gives a compilation error if the local inner class tries to use `num`.

---

## 17. Why must local variables be final or effectively final?

Local variables belong to a method call.

An inner object can sometimes continue to exist after that method has finished.

Java lets the inner class use the captured value of a local variable. The final rule keeps that value consistent.

### Cross question — Can a local inner class change the data inside an object?

Yes, if the object allows it.

The reference must remain effectively final.

```java
class Box {
    int value = 10;
}

class Outer {
    void show() {
        Box box = new Box();

        class Inner {
            void update() {
                box.value = 20;
            }
        }

        new Inner().update();

        System.out.println(box.value);
    }
}
```

**Output**

```text
20
```

Here, we changed the value inside the object.

We did not assign a new object to `box`.

---

# Part 5 — Anonymous Inner Class

## 18. What is an anonymous inner class?

An anonymous inner class is a class without a name.

We define it and create its object in the same expression.

We commonly use it when we need a small implementation of an interface or a class.

```java
public class Main {
    public static void main(String[] args) {
        Runnable r = new Runnable() {
            public void run() {
                System.out.println("Running in anonymous class");
            }
        };

        r.run();
    }
}
```

**Output**

```text
Running in anonymous class
```

Here, we created an anonymous class that implements the `Runnable` interface.

### Cross question — Does `r.run()` start a new thread?

No. Calling `r.run()` runs the method on the current thread.

To start a new thread using this `Runnable`, we can write

```java
Thread thread = new Thread(r);
thread.start();
```

---

## 19. Why do we use anonymous inner classes?

We use anonymous inner classes when we need to create a small class for a particular task.

For example,

- Handling a button click.
- Providing a `Runnable` task.
- Giving a different implementation of a method.

We can write the implementation where we need it.

---

## 20. Can an anonymous inner class extend a class?

Yes. An anonymous inner class can extend a class.

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal animal = new Animal() {
            void sound() {
                System.out.println("Dog barks");
            }
        };

        animal.sound();
    }
}
```

**Output**

```text
Dog barks
```

Here, the anonymous class extends `Animal` and overrides its `sound()` method.

### Cross question — Can an anonymous class implement an interface?

Yes. We already did this with `Runnable` in Question 18.

An anonymous class can extend one class or implement one interface using this syntax.

---

## 21. Can an anonymous inner class have a constructor?

An anonymous inner class cannot have a constructor written with its own class name because it has no name.

We can use an instance initializer block to set values when its object is created.

```java
class Animal {
    String name;
}

public class Main {
    public static void main(String[] args) {
        Animal animal = new Animal() {
            {
                name = "Tom";
            }
        };

        System.out.println(animal.name);
    }
}
```

**Output**

```text
Tom
```

The block inside the anonymous class sets the name.

### Cross question — Can we pass arguments to the parent constructor in an anonymous class?

Yes.

```java
class Animal {
    Animal(String name) {
        System.out.println(name);
    }
}

class Main {
    public static void main(String[] args) {
        Animal animal = new Animal("Tom") {
        };
    }
}
```

**Output**

```text
Tom
```

Here, `"Tom"` is passed to the parent class constructor.

---

## 22. What is the difference between a local inner class and an anonymous inner class?

| Local inner class | Anonymous inner class |
|---|---|
| Has a class name | Has no class name |
| Declared inside a method or block | Defined and created in one expression |
| Can have a named constructor | Cannot declare its own named constructor |
| Can create multiple objects using its name within its scope | Created through its anonymous class expression |

---

## 23. What is the difference between an anonymous inner class and a lambda expression?

Both can be used to provide a small implementation of a functional interface.

A lambda is shorter when we only need to implement the interface's single abstract method.

**Anonymous inner class**

```java
Runnable r = new Runnable() {
    public void run() {
        System.out.println("Hello");
    }
};
```

**Lambda expression**

```java
Runnable r = () -> {
    System.out.println("Hello");
};
```

Both can run the same task.

An anonymous class can also extend a class and declare extra members.

### Cross question — What is a functional interface?

A functional interface is an interface with one abstract method.

For example, `Runnable` has one abstract method called `run()`.

That is why we can use a lambda with `Runnable`.

---

# Part 6 — `this`, `super` and Other Keywords

## 24. What does `this` mean inside an inner class?

Inside a non-static inner class, `this` refers to the current inner object.

```java
class Outer {
    int num = 10;

    class Inner {
        int num = 20;

        void show() {
            System.out.println(this.num);
        }
    }
}
```

**Output when we call `show()`**

```text
20
```

Here, `this.num` refers to the variable of the inner object.

---

## 25. How can we access the outer class object from an inner class?

We use `OuterClassName.this`.

```java
class Outer {
    int num = 10;

    class Inner {
        int num = 20;

        void show() {
            System.out.println(this.num);
            System.out.println(Outer.this.num);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer outer = new Outer();
        Outer.Inner inner = outer.new Inner();

        inner.show();
    }
}
```

**Output**

```text
20
10
```

Here,

- `this.num` refers to the inner object's variable.
- `Outer.this.num` refers to the outer object's variable.

### Cross question — Can we use `Outer.this` inside a static nested class?

No. A static nested class does not have an associated outer object.

We can create or receive an outer object to access its instance members.

---

## 26. What does `super` mean inside an inner class?

`super` refers to the parent class of the inner class.

It does not refer to the outer class simply because the inner class is written inside it.

```java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Outer {
    class Dog extends Animal {
        void sound() {
            super.sound();
            System.out.println("Dog barks");
        }
    }
}
```

Here, `super.sound()` calls the method of `Animal`.

### Cross question — Can we use `super` to access the outer class?

No. To access the outer object, we use `Outer.this`.

For example,

```java
class Outer {
    int num = 10;

    class Inner {
        void show() {
            System.out.println(Outer.this.num);
        }
    }
}
```

---

## 27. Can an inner class have its own constructor?

Yes. An inner class can have its own constructor.

```java
class Outer {
    class Inner {
        String name;

        Inner(String name) {
            this.name = name;
        }

        void show() {
            System.out.println(name);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer outer = new Outer();

        Outer.Inner inner = outer.new Inner("Rahul");

        inner.show();
    }
}
```

**Output**

```text
Rahul
```

Here, `Inner(String name)` is the constructor of the inner class.

---

## 28. Can an inner class extend another class or implement an interface?

Yes. An inner class can extend a class or implement an interface.

```java
interface Speaker {
    void speak();
}

class Outer {
    class Person implements Speaker {
        public void speak() {
            System.out.println("Hello");
        }
    }
}
```

Here, `Person` is an inner class that implements the `Speaker` interface.

---

## 29. Can an inner class be an abstract class?

Yes. We can declare an inner class as abstract.

```java
class Outer {
    abstract class Animal {
        abstract void sound();
    }

    class Dog extends Animal {
        void sound() {
            System.out.println("Dog barks");
        }
    }
}
```

Here, `Animal` is an abstract inner class.

We can create an object of `Dog` because it provides the implementation of `sound()`.

---

## 30. Can an interface be declared inside a class?

Yes. We can declare an interface inside a class.

A member interface is automatically static.

```java
class Outer {
    interface Speaker {
        void speak();
    }
}

class Person implements Outer.Speaker {
    public void speak() {
        System.out.println("Hello");
    }
}
```

Here, `Speaker` is a nested interface.

### Cross question — Can an interface be a non-static inner interface?

No. A member interface is implicitly static.

It does not need an outer object.

[Oracle Java interface specification](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html)

---

## 31. Can we stop an inner class from accessing private members of the outer class?

Using `private` on an outer field does not stop its nested classes from accessing it.

A non-static inner class can access that field through its outer object.

If we use a static nested class, it has no outer object available automatically.

However, it can still access a private instance field if we give it an outer object reference.

To keep the classes completely separate, we can move the class outside the outer class and use access modifiers appropriately.

---

## 32. Can an inner class be serialized?

Yes. An inner class can implement `Serializable`.

However, a non-static member inner object can hold a reference to its outer object.

If that reference is included in default serialization, the outer object must also be serializable.

A static nested class does not automatically hold an outer object reference.

### Cross question — Why might serialization fail for an inner class?

If Java tries to serialize an object that does not implement `Serializable`, it can throw `NotSerializableException`.

For example, this can happen when an inner object holds a reference to a non-serializable outer object.

---

# Part 7 — Small Coding Practice

## 33. How do outer and inner classes work together?

Try this complete program.

```java
class Bank {
    private String bankName = "ABC Bank";

    class Account {
        private String customerName;

        Account(String customerName) {
            this.customerName = customerName;
        }

        void showDetails() {
            System.out.println("Bank: " + bankName);
            System.out.println("Customer: " + customerName);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Bank bank = new Bank();

        Bank.Account a1 = bank.new Account("Rahul");
        Bank.Account a2 = bank.new Account("Priya");

        a1.showDetails();
        a2.showDetails();
    }
}
```

**Output**

```text
Bank: ABC Bank
Customer: Rahul
Bank: ABC Bank
Customer: Priya
```

### How does this program work?

1. `new Bank()` creates the outer object.
2. `bank.new Account("Rahul")` creates the first inner object.
3. `bank.new Account("Priya")` creates the second inner object.
4. Both Account objects are linked to the same Bank object.
5. `showDetails()` accesses `bankName` from the outer class.
6. Each Account object has its own `customerName`.

### Cross question — Can two inner objects belong to different outer objects?

Yes.

```java
Bank bank1 = new Bank();
Bank bank2 = new Bank();

Bank.Account a1 = bank1.new Account("Rahul");
Bank.Account a2 = bank2.new Account("Priya");
```

Here, `a1` is linked to `bank1`, and `a2` is linked to `bank2`.

---

# Quick Interview Revision

| Question | Simple answer |
|---|---|
| What is an outer class? | A class that contains another class. |
| What is an inner class? | A non-static nested class. |
| What is a static nested class? | A nested class that does not need an outer object. |
| Can an inner class access private outer members? | Yes. |
| Can a static nested class directly access outer instance variables? | No. It needs an outer object. |
| What is a local inner class? | A class declared inside a method or block. |
| What is an anonymous inner class? | A class without a name. |
| What is effectively final? | A variable whose value is not reassigned after it is set. |
| What does `this` refer to inside an inner class? | The current inner object. |
| How do we refer to the outer object? | `Outer.this` |
| What does `super` refer to inside an inner class? | The parent class of the inner class. |
| Can an inner class have a constructor? | Yes. |
| Can an anonymous class have a named constructor? | No. |
| Can a nested interface be non-static? | No. A member interface is implicitly static. |
| Can a non-static inner class have static members? | Yes, from Java 16 onwards. |
| Can an inner class implement an interface? | Yes. |
| Can an inner class extend another class? | Yes. |

## Important points to remember for interviews

- **Non-static inner class** needs an outer object.
- **Static nested class** can be created without an outer object.
- **Local inner class** is declared inside a method or block.
- **Anonymous inner class** has no name.
- **`this`** refers to the current object.
- **`Outer.this`** refers to the outer object.
- **`super`** accesses the parent class of the current class.
- **Final or effectively final** local variables can be used inside local and anonymous classes.

**Your notes are now ready for revision.** The main corrections were about accessing private members, using `super`, nested interfaces and static members inside inner classes.
