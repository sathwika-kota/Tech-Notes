### Why Wrapper Classes Exist (Very Important Foundation)

#### ❌ Java is NOT a Pure Object-Oriented Language

Java claims OOP, **but it breaks one rule**:

 It has **8 primitive data types**  
`byte, short, int, long, float, double, char, boolean`

These **are NOT objects**:

- Stored as **raw values**
- **No methods**
- Faster, but limited
Example:
```java
int x = 10;
// x. ❌ → no methods available
```

#### The Problem

Many core Java features **work only with objects**, not primitives.

Examples:
- **Collections Framework** → `ArrayList`, `HashMap`, `Set`
- **Generics**
- **Frameworks (Spring, Hibernate)**
❌ This is illegal:
```java
ArrayList<int> list = new ArrayList<>(); // ❌ ERROR
```

#### The Solution → Wrapper Classes

Wrapper classes **wrap a primitive into an object**.
```java
ArrayList<Integer> list = new ArrayList<>(); // ✅
```
This is **exactly why wrapper classes exist**.

### What Are Wrapper Classes?

#### definition

A **wrapper class** is a **class version of a primitive data type**.

|Primitive|Wrapper|
|---|---|
|byte|Byte|
|short|Short|
|int|Integer|
|long|Long|
|float|Float|
|double|Double|
|char|Character|
|boolean|Boolean|
#### What Happens Internally?

When you wrap a primitive:

- Data moves from **stack → heap**
- It becomes an **object**
- Methods become available
Example:
```java
int a = 10;                 // primitive (stack)
Integer b = new Integer(10); // object (heap)
```
Now :
```java
b.toString();
b.compareTo(20);
```
#### Primitive vs Wrapper (Core Difference)
| Feature             | Primitive | Wrapper |
| ------------------- | --------- | ------- |
| Is Object           | ❌ No      | ✅ Yes   |
| Stored in           | Stack     | Heap    |
| Has Methods         | ❌ No      | ✅ Yes   |
| Can be null         | ❌ No      | ✅ Yes   |
| Used in Collections | ❌ No      | ✅ Yes   |
### Autoboxing (Java Makes Life Easy)

#### What is Autoboxing?

**Automatic conversion of primitive → wrapper object**
Java does this **implicitly** (behind the scenes)
```java
Integer b = 1; // autoboxing
```
Equivalent to:
```java
Integer b = Integer.valueOf(1);
```
✔ No manual conversion needed  
✔ Introduced in **Java 5**
```java
public class AutoBoxingBasics {
    public static void main(String[] args) {

        int a = 10;
        Integer i = a;          // int → Integer

        byte b = 5;
        Byte by = b;            // byte → Byte

        short s = 20;
        Short sh = s;           // short → Short

        long l = 100L;
        Long lo = l;            // long → Long

        float f = 10.5f;
        Float fl = f;           // float → Float

        double d = 99.99;
        Double db = d;          // double → Double

        char c = 'A';
        Character ch = c;       // char → Character

        boolean flag = true;
        Boolean bl = flag;      // boolean → Boolean
    }
}
```
### Autounboxing (Reverse Process)

####  What is Autounboxing?

**Automatic conversion of wrapper → primitive**
```java
Integer b = 10;
int c = b; // autounboxing
```
Equivalent to:
```java
int c = b.intValue();
```
#### ⚠️ IMPORTANT INTERVIEW TRAP (NULL)
```java
Integer x = null;
int y = x; // ❌ NullPointerException
```
Why?

- Autounboxing tries to extract a value
- But `null` has no value

### Wrapper Classes Can Hold `null`

#### Primitives **cannot**:
```java
int a = null; // ❌
```
#### Wrappers **can**:
```java
Integer a = null; // ✅
```
This is **critical in real projects**, especially:

- Databases
- APIs
- Optional values

#### Utility Methods in Wrapper Classes (Very Important)
Wrapper classes are **utility-rich**.
##### Min / Max
```java
int max = Integer.max(10, 20);
int min = Integer.min(10, 20);
```
##### Binary Conversion
```java
String binary = Integer.toBinaryString(10);
System.out.println(binary); // 1010
```
##### String → Number Parsing
```java
Integer x = Integer.valueOf("123");
int y = Integer.parseInt("456");
```
Difference:
- `valueOf()` → returns **wrapper**
- `parseInt()` → returns **primitive**

### Why Collections FORCE Wrapper Classes
```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10); // autoboxing happens here
list.add(20);

int x = list.get(0); // autounboxing happens here
```
Internally:
- `10` → `Integer.valueOf(10)`
- `Integer` → `intValue()`
This **bridge** between primitive & object world is the **core purpose** of wrapper classes.

#### Memory Perspective (Simplified)
```java
int a = 10;
Integer b = 10;
```
- `a` → stored directly (stack)
- `b` → reference in stack → object in heap
Wrapper = **object overhead + functionality**

```java
import java.util.ArrayList;

public class WrapperDemo {
    public static void main(String[] args) {

        // Autoboxing
        Integer a = 10;

        // Autounboxing
        int b = a;

        // Utility methods
        System.out.println(Integer.max(10, 20));
        System.out.println(Integer.toBinaryString(10));

        // Collection usage
        ArrayList<Integer> list = new ArrayList<>();
        list.add(100);
        list.add(200);

        for (int x : list) { // autounboxing
            System.out.println(x);
        }
    }
}
```

## Manual Boxing & UnBoxing

#### Manual Boxing
```java
public class ManualBoxing1 {
    public static void main(String[] args) {

        int a = 10;                     // primitive
        Integer obj = new Integer(a);   // manual boxing

        System.out.println(obj);
    }
}
```

#### Manual unboxing
```java
public class ManualUnboxing {
    public static void main(String[] args) {

        Integer obj = Integer.valueOf(50); // wrapper
        int a = obj.intValue();             // manual unboxing

        System.out.println(a);
    }
}
```

