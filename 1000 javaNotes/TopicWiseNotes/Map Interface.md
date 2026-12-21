### What is **Map** in Java?

**Map** is **NOT** a part of the `Collection` interface, but it is a **core part of the Java Collections Framework**.

 A **Map stores data as _key–value pairs_**  
 **Keys are unique**, values **can be duplicate**
```java
Key   →   Value
101   →   "Alice"
102   →   "Bob"
```
### Why Map is NOT a Collection?
| Collection               | Map                       |
| ------------------------ | ------------------------- |
| Stores single values     | Stores key–value pairs    |
| add(), remove()          | put(), get(), remove(key) |
| Allows duplicates (List) | Keys must be unique       |
Because Map’s **data structure & operations are different**, Java kept it separate.

#### Map Interface Hierarchy
Map (interface)
 ├── HashMap
 │    └── LinkedHashMap
 ├── TreeMap
 ├── Hashtable (legacy)
 │    └── Properties

#### Core **Map Interface Methods** (VERY IMPORTANT)

put(K key, V value)
get(Object key)
remove(Object key)
containsKey(Object key)
containsValue(Object value)
keySet()
values()
entrySet()
size()
isEmpty()

### HashMap (MOST USED 🔥)

####  What is HashMap?

- Uses **Hashing**
- **No order guaranteed**
- **Fast (O(1))**
- Allows **one null key**, multiple null values
- **Not synchronized**

```java
import java.util.*;

public class HashMapDemo {
    public static void main(String[] args) {
        Map<Integer, String> map = new HashMap<>();

        map.put(1, "Java");
        map.put(2, "Spring");
        map.put(3, "React");

        System.out.println(map.get(2)); // Spring

        for (Map.Entry<Integer, String> entry : map.entrySet()) {
            System.out.println(entry.getKey() + " -> " + entry.getValue());
        }
    }
}
```
**Use when:** performance matters, order not required  
**Interview note:** Default choice in projects

###  LinkedHashMap (ORDER PRESERVED)

#### What is LinkedHashMap?

- Maintains **insertion order**
- Slightly slower than HashMap
- Allows **one null key**

```java
Map<Integer, String> map = new LinkedHashMap<>();
map.put(3, "C");
map.put(1, "Java");
map.put(2, "Python");

System.out.println(map);
// Output: {3=C, 1=Java, 2=Python}
```

### TreeMap (SORTED MAP)

#### What is TreeMap?

- Stores keys in **sorted order**
- Uses **Red-Black Tree**
- ❌ No null key
- Slower (O(log n))

```java
Map<Integer, String> map = new TreeMap<>();
map.put(3, "C");
map.put(1, "Java");
map.put(2, "Python");

System.out.println(map);
// Output: {1=Java, 2=Python, 3=C}
```
**Use when:** sorted data required  
**Interview favorite**

### Hashtable (LEGACY ❌)

#### Why NOT recommended?

- Synchronized (slow)
- No null key/value
- Legacy class
```java
Map<Integer, String> map = new Hashtable<>();
```
**Use:** Almost never (use `ConcurrentHashMap` instead)

#### Iterating a Map (BEST PRACTICE)
Using `entrySet()` (BEST)
```java
for (Map.Entry<Integer, String> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
}
```

Using `keySet()`

```java
for (Integer key : map.keySet()) {
    System.out.println(key + " = " + map.get(key));
}
```

Full code :

```java
import java.util.HashMap;
import java.util.Map;

public class MapIterationDemo {

    public static void main(String[] args) {

        // Step 1: Create a Map
        Map<Integer, String> map = new HashMap<>();

        // Step 2: Add key-value pairs
        map.put(101, "Java");
        map.put(102, "Spring");
        map.put(103, "React");

        // ===============================
        // Method 1: Using entrySet()
        // ===============================
        System.out.println("Iteration using entrySet():");

        for (Map.Entry<Integer, String> entry : map.entrySet()) {
            Integer key = entry.getKey();
            String value = entry.getValue();

            System.out.println(key + " = " + value);
        }

        // ===============================
        // Method 2: Using keySet()
        // ===============================
        System.out.println("\nIteration using keySet():");

        for (Integer key : map.keySet()) {
            String value = map.get(key);
            System.out.println(key + " = " + value);
        }
    }
}

```
#### HashMap vs TreeMap vs LinkedHashMap

| Feature        | HashMap    | LinkedHashMap | TreeMap        |
| -------------- | ---------- | ------------- | -------------- |
| Order          | ❌ No       | ✅ Insertion   | ✅ Sorted       |
| Performance    | ⭐ Fastest  | Medium        | Slow           |
| Null key       | 1 allowed  | 1 allowed     | ❌              |
| Data Structure | Hash Table | Hash + DLL    | Red-Black Tree |
