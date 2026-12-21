### What is the **List** interface?

`List` is a **subinterface of `Collection`** in `java.util` that represents an **ordered collection** (also called a sequence).

 **Key idea:**  
A `List` stores elements **in insertion order** and allows **duplicate values**.

```java
List<String> names = new ArrayList<>();
names.add("Ram");
names.add("Ram");   // allowed
names.add("Shyam");
```

### Why do we need `List`?

Arrays had problems:

- Fixed size
- No inbuilt methods (search, delete, insert)
- No generics support (initially)

✅ `List` solves this by providing:

- Dynamic size
- Rich APIs (`add`, `remove`, `get`, etc.)
- Type safety with generics
- Multiple implementations optimized for different use-cases

#### Important characteristics of `List`
| Feature            | Supported?                        |
| ------------------ | --------------------------------- |
| Ordered            | ✅ Yes                             |
| Index-based access | ✅ Yes                             |
| Duplicates         | ✅ Yes                             |
| Null elements      | ✅ Yes (depends on implementation) |
#### Commonly used **List implementations**
#### 1. `ArrayList`

- Backed by **dynamic array**
- Fast **random access**
- Slow insert/delete in middle

```java
List<Integer> list = new ArrayList<>();
list.add(10);
list.add(20);
System.out.println(list.get(0)); // 10
```
Use when:
- Read operations are more than writes

#### 2. `LinkedList`

- Backed by **doubly linked list**
- Fast insert/delete
- Slow random access
```java
List<Integer> list = new LinkedList<>();
list.add(10);
list.add(20);
```
Use when:
- Frequent insertion/deletion

#### Important methods in `List` interface

```java
add(E e)
add(int index, E e)
get(int index)
set(int index, E e)
remove(int index)
remove(Object o)
size()
contains(Object o)
indexOf(Object o)
lastIndexOf(Object o)
```

```java
List<String> list = new ArrayList<>();
list.add("A");
list.add("B");
list.add(1, "C");

System.out.println(list); // [A, C, B]
```

#### Iterating a List (must know)
```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class ListIterationDemo {

    public static void main(String[] args) {

        // Creating a List
        List<String> list = new ArrayList<>();

        // Adding elements
        list.add("Java");
        list.add("Spring");
        list.add("Hibernate");
        list.add("React");

        System.out.println("Using for-each loop:");
        // For-each loop
        for (String s : list) {
            System.out.println(s);
        }

        System.out.println("\nUsing Iterator:");
        // Iterator
        Iterator<String> it = list.iterator();
        while (it.hasNext()) {
            System.out.println(it.next());
        }
    }
}
```

#### `List` vs `Set` (interview favorite)
| Feature      | List       | Set            |
| ------------ | ---------- | -------------- |
| Order        | Maintained | Not guaranteed |
| Duplicates   | Allowed    | Not allowed    |
| Index access | Yes        | No             |
