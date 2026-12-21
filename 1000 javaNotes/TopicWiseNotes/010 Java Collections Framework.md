### Introduction to Java Collections Framework

#### What is a Collection?
A **collection** is an object that can store **multiple elements** as a single unit.
#### Why Collections Framework?
Older classes like `Array`, `Vector`, `Hashtable` had problems:
- No common architecture
- Poor performance
- Limited methods
- No type safety (before generics)
➡ **Collections Framework** solves this by providing:
- Unified architecture
- Reusable data structures
- Algorithms (sorting, searching)
- Type safety (Generics)

## Java Collections Framework — Complete & Clear Explanation

#### `java.util` Package

The **`java.util` package** contains all the **interfaces and classes** required to work with the **Java Collections Framework**.

It includes:
- Collection interfaces (List, Set, Queue, etc.)
- Concrete classes (ArrayList, HashSet, LinkedList, etc.)
- Utility classes like **`Collections`**
- Iterator-related interfaces

### Iterable Interface (Root of Iteration)

- The **`Iterable` interface** is the **topmost interface** in the collection hierarchy.
- It provides the **`iterator()` method**, which allows traversal of elements.
```java
Iterator<T> iterator();
```
✔ Any class that implements `Iterable` can be used in:
for-each loop

### Collection Interface (Root of Collection Framework)

- The **`Collection` interface** extends `Iterable`
- It acts as the **root interface** of the entire **Collection Framework** (except Map)
### Why is `Collection` important?

It defines **basic operations** that **every collection must support**, such as:

- Adding elements
- Removing elements
- Checking size
- Clearing elements

### Common Methods in `Collection` Interface:
```java
add()
remove()
size()
clear()
isEmpty()
contains()
iterator()
```
These methods are defined **once** in the interface so:
- Method names are **universal**
- All collections behave consistently
- Polymorphism is possible

### All Collections Extend Collection Interface

All major collection types inherit:

- Iteration capability (from `Iterable`)
- Common behavior (from `Collection`)
### Main Sub-Interfaces:

- **List** → Ordered, allows duplicates
- **Set** → No duplicates
- **Queue / Deque** → FIFO / LIFO behavior

![[collectionsImage.png]]
### Classes Implement These Interfaces

Examples:

- `ArrayList`, `LinkedList` → List
- `HashSet`, `LinkedHashSet` → Set
- `PriorityQueue`, `ArrayDeque` → Queue

Each class:

- Implements `Collection`
- Inherits iterator + common methods
- Has its **own internal implementation style**

### Collections Framework = Interfaces + Classes

⚠ Important distinction:
#### Collections **Framework**

- A **concept**
- Includes:
    - Interfaces
    - Classes
    - Algorithms
        
#### Collection

- An **interface**
- Root of collection hierarchy
#### Collections

- A **utility class**
utility classes are those :
- All methods are static
- No object creation (`new Math()` ❌)
- Used as: `Math.methodName()`

```java
public class MathDemo {
    public static void main(String[] args) {

        System.out.println(Math.max(10, 20));
        System.out.println(Math.sqrt(16));
        System.out.println(Math.pow(2, 3));
    }
}
```

```java
Collections.sort(list);
Collections.reverse(list);
Collections.max(list);

```

Throws `NullPointerException` if:
- Collection is null
- Object passed is null

 [[List Interface]]
 [[Queue Interface]]
 [[Set Interface]]
 [[Map Interface]]
 