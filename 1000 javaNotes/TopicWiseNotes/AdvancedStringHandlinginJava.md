### StringBuffer
#### What it is

- A **mutable** sequence of characters
- **Thread-safe** (synchronized)
- Slower than StringBuilder
 Use when **multiple threads modify the same string**

#### Why it exists
`String` is **immutable** → every modification creates a new object  
`StringBuffer` avoids that by modifying **the same object**

```java
StringBuffer sb = new StringBuffer("TAT");
sb.append(" Academy");

System.out.println(sb); // TAT Academy
```
##### Memory behavior
```java
Heap:
StringBuffer object
"TAT" → "TAT Academy" (same object modified)

```

Storage : heap memory
#### Common Methods
|Method|Use|
|---|---|
|`append()`|add text|
|`insert()`|insert at index|
|`delete()`|remove characters|
|`reverse()`|reverse string|
|`capacity()`|buffer size|
### StringBuilder

#### What it is

- **Mutable**
- **NOT thread-safe**
- **Faster than StringBuffer**

Use in **single-threaded applications**

```java
StringBuilder sb = new StringBuilder("TAT");
sb.append(" Academy");

System.out.println(sb); // TAT Academy
```

####  Difference from StringBuffer
| Feature     | StringBuffer | StringBuilder |
| ----------- | ------------ | ------------- |
| Mutability  | ✅ Yes        | ✅ Yes         |
| Thread-safe | ✅ Yes        | ❌ No          |
| Performance | Slow         | Fast          |
| Introduced  | Java 1.0     | Java 1.5      |
Storage : heap memory
### StringTokenizer
#### What it is

- Used to **split a string into tokens**
- Legacy class (`java.util`)
- Older alternative to `split()`

```java
import java.util.StringTokenizer;

public class TokenDemo {
    public static void main(String[] args) {

        StringTokenizer st =
            new StringTokenizer("TAT Java Academy", " ");

        while (st.hasMoreTokens()) {
            System.out.println(st.nextToken());
        }
    }
}

```

```java
TAT
Java
Academy
```
#### Important methods
| Method            | Meaning                 |
| ----------------- | ----------------------- |
| `hasMoreTokens()` | checks remaining tokens |
| `nextToken()`     | returns next token      |
| `countTokens()`   | number of tokens        |

#####  Why not used much now?

- Less flexible
- Not regex-based
- `String.split()` is preferred

### final code

```java
import java.util.StringTokenizer;

public class AllStringsDemo {
    public static void main(String[] args) {

        // StringBuffer
        StringBuffer sbuf = new StringBuffer("TAT");
        sbuf.append(" Academy");

        // StringBuilder
        StringBuilder sbld = new StringBuilder("Java");
        sbld.append(" Learning");

        // StringTokenizer
        StringTokenizer st =
            new StringTokenizer("TAT Java Academy", " ");

        System.out.println(sbuf);
        System.out.println(sbld);

        while (st.hasMoreTokens()) {
            System.out.println(st.nextToken());
        }
    }
}
```

### StringJoiner in Java

#### What is StringJoiner?

 **`StringJoiner` (java.util)** is used to **join multiple strings using a delimiter**, with **optional prefix and suffix**.
Introduced in **Java 8**.

#### Constructors
| Constructor                               | Meaning                              |
| ----------------------------------------- | ------------------------------------ |
| `StringJoiner(delimiter)`                 | Joins strings using delimiter        |
| `StringJoiner(delimiter, prefix, suffix)` | Adds prefix at start & suffix at end |
⚠ **Throws `NullPointerException`** if delimiter / prefix / suffix is `null`.

#### Why StringJoiner?

- Cleaner than manual concatenation
- Avoids extra delimiters
- Used internally by **Streams (`Collectors.joining`)**

#### Methods of StringJoiner (Complete)
| Method               | What it does                            |
| -------------------- | --------------------------------------- |
| `add(str)`           | Adds element (if `null`, adds `"null"`) |
| `length()`           | Length of final string                  |
| `merge(otherSJ)`     | Merges another StringJoiner             |
| `toString()`         | Converts to String                      |
| `setEmptyValue(str)` | Output when no elements added           |
#### ONE PROGRAM (covers everything)
```java
import java.util.StringJoiner;

public class StringJoinerDemo {
    public static void main(String[] args) {

        // 1. Basic StringJoiner
        StringJoiner sj1 = new StringJoiner(",");
        sj1.setEmptyValue("sj1 is empty");
        System.out.println(sj1);   // empty case

        sj1.add("Ram").add("Shyam");
        System.out.println(sj1);
        System.out.println("Length of sj1 : " + sj1.length());

        // 2. StringJoiner with prefix & suffix
        StringJoiner sj2 = new StringJoiner(":", "[", "]");
        sj2.add("Alice").add("Bob");

        // 3. merge()
        sj1.merge(sj2);

        System.out.println(sj1);
        System.out.println("Length of new sj1 : " + sj1.length());
    }
}
```

#### Important Rules (Interview Gold)

- `add(null)` → adds `"null"`
- `merge()` uses **other object's delimiter**
- `setEmptyValue()` works **only if no elements added**
- Result is produced **only when `toString()` is called**

#### Comparison (Very Important)
|Feature|StringJoiner|StringBuilder|
|---|---|---|
|Purpose|Join strings with delimiter|General string modification|
|Delimiter handling|Automatic|Manual|
|Prefix/Suffix|✅ Yes|❌ No|
|Java Version|Java 8|Java 5|
