### What is `Set`?

In Java, **`Set` is an interface** present in `java.util` package that represents a **collection of unique elements**.

> **Key rule:**  
> ❌ No duplicates  
> ✔ Each element is unique

`Set` is a **child interface of `Collection`**.

```java
public interface Set<E> extends Collection<E>
```

### Why was `Set` introduced?

Before collections, handling **uniqueness** was manual (loops, checks).

`Set` was introduced to:
- Automatically **prevent duplicates**
- Represent **mathematical sets**
- Improve **data integrity**
- Simplify code logic

Example use cases:
- Roll numbers    
- Email IDs
- Usernames
- Unique IDs

### How does `Set` ensure uniqueness?

- Internally uses **`equals()`** and **`hashCode()`**
- If both match → duplicate → rejected
```java
set.add("Java");
set.add("Java"); // ignored
```

#### Important Characteristics of `Set`
| Feature            | Description               |
| ------------------ | ------------------------- |
| Duplicates         | ❌ Not allowed             |
| Index-based access | ❌ No                      |
| Order              | Depends on implementation |
| Null values        | Depends on implementation |
#### Implementations of `Set`

### 1. `HashSet`

**Most commonly used**

**Features**

- No order guaranteed
- Fast performance
- Allows **one null**
- Uses **Hashing**

```java
import java.util.*;

public class HashSetDemo {
    public static void main(String[] args) {
        Set<Integer> set = new HashSet<>();

        set.add(10);
        set.add(20);
        set.add(10); // duplicate
        set.add(null);

        System.out.println(set);
    }
}
```

### 2. `LinkedHashSet`

**Maintains insertion order**

**Features**

- No duplicates
- Preserves insertion order
- Slightly slower than HashSet

```java
Set<String> set = new LinkedHashSet<>();

set.add("Java");
set.add("Python");
set.add("C++");

System.out.println(set);
```

Best for: **Fast search, insert, delete**.
### 3. `TreeSet`

**Sorted Set implementation**

**Features**

- Elements sorted (ascending by default)
- No null allowed
- Slower (uses Red-Black Tree)
```java
Set<Integer> set = new TreeSet<>();

set.add(40);
set.add(10);
set.add(30);

System.out.println(set);
```
Best for: **Sorted data**

#### Commonly Used Methods (from `Collection`)
```java
add()
remove()
contains()
size()
isEmpty()
clear()
```

#### Iterating a Set
```java
import java.util.HashSet;
import java.util.Iterator;
import java.util.Set;

public class SetIterationDemo {

    public static void main(String[] args) {

        // Creating a Set
        Set<String> set = new HashSet<>();

        // Adding elements
        set.add("Java");
        set.add("Python");
        set.add("C++");
        set.add("Java"); // duplicate (ignored)

        // -------------------------------
        // 1️⃣ Using Enhanced For Loop
        // -------------------------------
        System.out.println("Using Enhanced For Loop:");
        for (String s : set) {
            System.out.println(s);
        }

        // -------------------------------
        // 2️⃣ Using Iterator
        // -------------------------------
        System.out.println("\nUsing Iterator:");
        Iterator<String> itr = set.iterator();

        while (itr.hasNext()) {
            System.out.println(itr.next());
        }
    }
}
```
