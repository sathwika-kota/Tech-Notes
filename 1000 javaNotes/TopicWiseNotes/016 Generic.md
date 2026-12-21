### Why Generics? (CORE REASON)
#### ❌ Problem before Java 5 (No Generics)
```java
import java.util.*;

public class BeforeGenerics {
    public static void main(String[] args) {
        ArrayList list = new ArrayList(); // raw type
        list.add("Hello");
        list.add(10);   // allowed ❌

        String s = (String) list.get(1); // Runtime error ❌
    }
}
```

**Problem**
- No **type safety**
- Manual casting
- `ClassCastException` at runtime

#### Solution: Generics
```java
import java.util.*;

public class AfterGenerics {
    public static void main(String[] args) {
        ArrayList<String> list = new ArrayList<>();
        list.add("Hello");
        // list.add(10); ❌ compile-time error

        String s = list.get(0); // No cast needed ✅
    }
}
```
✔ Compile-time safety  
✔ No runtime surprises  
✔ Cleaner code

### Generic Classes
##### Basic Generic Class
```java
class Box<T> {
    private T value;

    void set(T value) {
        this.value = value;
    }

    T get() {
        return value;
    }
}

public class TestBox {
    public static void main(String[] args) {
        Box<Integer> b1 = new Box<>();
        b1.set(10);

        Box<String> b2 = new Box<>();
        b2.set("Java");

        System.out.println(b1.get());
        System.out.println(b2.get());
    }
}
```

 `T` = Type Parameter  
 Decided **at object creation**, not class creation

#### Multiple Type Parameters
```java
class Pair<K, V> {
    K key;
    V value;

    Pair(K key, V value) {
        this.key = key;
        this.value = value;
    }
}

public class TestPair {
    public static void main(String[] args) {
        Pair<Integer, String> p = new Pair<>(1, "One");
        System.out.println(p.key + " " + p.value);
    }
}
```

✔ Used heavily in `Map<K, V>`

#### Generic Interfaces
##### Interface
```java
interface Printer<T> {
    void print(T data);
}
```
##### Implementation
```java
class StringPrinter implements Printer<String> {
    public void print(String data) {
        System.out.println(data);
    }
}

public class TestPrinter {
    public static void main(String[] args) {
        Printer<String> p = new StringPrinter();
        p.print("Hello Generics");
    }
}
```


#### Bounded Type Parameters

##### What are Bounded Type Parameters?
**Bounded Type Parameters** restrict the **type** that can be passed to a generic class or method.
Instead of allowing _any_ type (`T`), you say:
> “Only types that are **a subclass of** X are allowed".

##### 2️ Why do we need them? (VERY IMPORTANT)

Without bounds:
- You **cannot use methods** of a class
- Java compiler has **no guarantee** about the type
Example Problem:
```java
class Test<T> {
    void print(T value) {
        // value.doubleValue(); ❌ Compile-time error
    }
}
```

Why?  
👉 `T` could be `String`, `Object`, anything.
##### Upper Bound (`extends`)
```java
class Calculator<T extends Number> {
    double square(T num) {
        return num.doubleValue() * num.doubleValue();
    }
}

public class TestBound {
    public static void main(String[] args) {
        Calculator<Integer> c1 = new Calculator<>();
        Calculator<Double> c2 = new Calculator<>();

        // Calculator<String> ❌ not allowed
        System.out.println(c1.square(4));
    }
}
```
✔ Only `Number` & subclasses allowed  
✔ Enables calling methods of `Number`

##### Bounded Generic Method
```java
class Demo {

    static <T extends Comparable<T>> T findMax(T a, T b) {
        return (a.compareTo(b) > 0) ? a : b;
    }

    public static void main(String[] args) {
        System.out.println(findMax(10, 20));
        System.out.println(findMax("apple", "banana"));
    }
}
```

✔ Why this works
    Integer implements Comparable
    String implements Comparable

#### 6️ Multiple Bounds (IMPORTANT FOR INTERVIEWS)

##### Syntax
```java
<T extends Class & Interface1 & Interface2>
```
⚠ Rule:
- **Class first**
- **Then interfaces**
```java
class Example<T extends Number & Comparable<T>> {

    T max(T a, T b) {
        return (a.compareTo(b) > 0) ? a : b;
    }
}
```

```java
class Example<T extends Number & Comparable<T>> {

    T max(T a, T b) {
        // compareTo() is safe because T implements Comparable<T>
        return (a.compareTo(b) > 0) ? a : b;
    }
}

public class Demo {
    public static void main(String[] args) {

        // ✔ Integer extends Number AND implements Comparable<Integer>
        Example<Integer> intExample = new Example<>();
        System.out.println(intExample.max(10, 20));   // Output: 20

        // ✔ Double extends Number AND implements Comparable<Double>
        Example<Double> doubleExample = new Example<>();
        System.out.println(doubleExample.max(5.5, 3.2)); // Output: 5.5

        // ❌ Compilation error examples (for understanding):
        // Example<String> strExample = new Example<>();
        // String does NOT extend Number

        // Example<Object> objExample = new Example<>();
        // Object does NOT implement Comparable<Object>
    }
}
```

#### Interface as Bound
```java
class Printer<T extends Runnable> {
    void runTask(T task) {
        task.run();
    }
}
```

```java
class Printer<T extends Runnable> {

    void runTask(T task) {
        // Safe call because T is guaranteed to implement Runnable
        task.run();
    }
}

// A class that implements Runnable
class MyTask implements Runnable {

    @Override
    public void run() {
        System.out.println("Task is running...");
    }
}

public class Demo {
    public static void main(String[] args) {

        // ✔ Allowed: MyTask implements Runnable
        Printer<MyTask> printer = new Printer<>();
        printer.runTask(new MyTask());

        // ✔ Allowed: Thread implements Runnable
        Printer<Thread> threadPrinter = new Printer<>();
        threadPrinter.runTask(new Thread(() ->
                System.out.println("Thread task running...")
        ));

        // ❌ Not allowed (compile-time error):
        // Printer<String> p = new Printer<>();
        // String does NOT implement Runnable
    }
}
```

#### Generics with Enums
Enums are **already type-safe**, but methods can be generic.
```java
enum Status {
    SUCCESS, FAILURE;

    <T> void print(T value) {
        System.out.println(value);
    }
}

public class TestEnum {
    public static void main(String[] args) {
        Status.SUCCESS.print(100);
        Status.FAILURE.print("Error");
    }
}
```
✔ Enum itself is NOT generic  
✔ Methods inside enum **can be**

#### Generic Constructors
Even if the class is **not generic**, constructor can be.
```java
class Sample {
    <T> Sample(T value) {
        System.out.println(value);
    }
}

public class TestConstructor {
    public static void main(String[] args) {
        new Sample(10);
        new Sample("Hello");
    }
}
```
Very useful for logging / utilities

###### **Multiple Type Parameters in Constructors**

```java
class Test<T> {  
    private T value;  
  
    // Generic constructor  
    <U> Test(U input) {  
        System.out.println(input.getClass().getName());  
    }  
}  
public class Main {  
    public static void main(String[] args) {  
        Test<Integer> test = new Test<>(12.34);  // Output: java.lang.Double  
    }  
}
```

###### **Multiple Type Parameters in Constructors**

```java
class Pair {  
    // Generic constructor with two type parameters  
    <A, B> Pair(A first, B second) {  
        System.out.println("First: " + first + ", Second: " + second);  
    }  
}  
  
public class Main {  
    public static void main(String[] args) {  
        new Pair(10, "Ten");  // Integer and String  
        new Pair(3.14, 42);   // Double and Integer  
    }  
}
```

##### **Bounded Type Parameters in Generic Constructors**

```java
class NumberPrinter {  
    // Bounded type parameter for generic constructor  
    <T extends Number> NumberPrinter(T number) {  
        System.out.println("Number: " + number);  
    }  
}  
  
public class Main {  
    public static void main(String[] args) {  
        new NumberPrinter(100);  // Integer is a subclass of Number  
        new NumberPrinter(3.14);  // Double is a subclass of Number  
          
        // The following would cause a compile-time error because String is not a subclass of Number  
        // new NumberPrinter("Hello");    
    }  
}
```
#### Generic Methods
Simple Generic Method
```java
class Utils {
    static <T> void print(T value) {
        System.out.println(value);
    }
}

public class TestMethod {
    public static void main(String[] args) {
        Utils.print(10);
        Utils.print("Java");
        Utils.print(3.14);
    }
}
```
##### Generic Method with Return
```java
static <T> T getFirst(T[] arr) {
    return arr[0];
}
```

## Wildcards (`?`) — MOST CONFUSING PART (Listen carefully)

### ❌ Without Wildcards (Problem)

