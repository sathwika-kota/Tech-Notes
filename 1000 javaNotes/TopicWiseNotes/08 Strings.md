### What is a String?

- A **String** is an **object** that stores a **sequence of characters**
- In Java, characters are stored using **UTF-16 (16 bits per char)**
- Strings behave like **read-only character arrays**
```java
String name = "Geeks";

```

#### String Constant Pool (SCP)

- A **special memory area inside Heap**
- Stores **string literals**    
- Prevents duplicate string objects → **memory efficient**

```java 
String s1 = "Welcome";
String s2 = "Welcome";  // points to same object in SCP

```

✔ JVM checks SCP first  
✔ If exists → reuse  
✔ If not → create new object in SCP

![[JVMMemoryArea.png]]

```java
public class StringMemory {
    public static void main(String[] args) {

        String s1 = "TAT";               // String Literal
        String s2 = "TAT";               // String Literal (reuses pool)
        String s3 = new String("TAT");   // String Object        
        String s4 = new String("TAT");   // String Object (new object)

        System.out.println(s1);
        System.out.println(s2);
        System.out.println(s3);
        System.out.println(s4);
    }
}
```
#### Ways of Creating Strings
##### Using String Literal
```java
String s = "GeeksforGeeks";

```

- Stored in **String Constant Pool**
- No new object if already exists

#### Using `new` Keyword

```java
String s = new String("Welcome");
```
- Object created in **Heap (non-pool)**
- Literal still goes to SCP
- Always creates a **new object**

#### Memory Allocation (Important)

- **Objects → Heap**
- **Reference variables → Stack**
- **String literals → String Constant Pool (Heap)**

#### Why String Pool moved from PermGen to Heap?

- PermGen had **limited space**
- Too many strings caused memory issues
- From **Java 7+**, SCP moved to **Heap** → better GC & scalability

#### String Immutability

- **Strings are immutable**
- Once created → **cannot be changed**
- Any modification creates a **new String object**

```java
String s = "hello";
s.toUpperCase();   // creates "HELLO"

```

`s` still points to `"hello"`

### CharSequence Interface

Implemented by:

- `String` → immutable
- `StringBuffer` → mutable + thread-safe
- `StringBuilder` → mutable + NOT thread-safe

#### String vs StringBuffer vs StringBuilder

| Feature     | String     | StringBuffer | StringBuilder |
| ----------- | ---------- | ------------ | ------------- |
| Mutability  | ❌ No       | ✅ Yes        | ✅ Yes         |
| Thread-safe | Yes        | Yes          | No            |
| Performance | Slow       | Medium       | Fast          |
| Use case    | Fixed text | Multi-thread | Single-thread |

#### StringBuilder Example
```java
StringBuilder sb = new StringBuilder();
sb.append("GFG");
```

#### Constructing Strings
##### From byte array
```java
byte[] ascii = {71, 70, 71};
String s = new String(ascii);        // GFG
String s2 = new String(ascii, 1, 2); // FG
```
##### From char array
```java
char[] ch = {'G','f','g'};
String s1 = new String(ch);
String s2 = new String(s1);
```

### StringTokenizer (Basics)

- Splits string into tokens
```java
StringTokenizer st =
    new StringTokenizer("Hello Geeks how are you");
```
output :

Hello | Geeks | how | are | you

[[StringMethods]]
[[StringConstructors]]
[[AdvancedStringHandlinginJava]]
