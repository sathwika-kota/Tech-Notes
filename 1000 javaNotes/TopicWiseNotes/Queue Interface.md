### What is a Queue?

A **Queue** follows **FIFO** order  
➡ **First In, First Out**  
(Think: people standing in a line)

#### Where Queue fits in Collections
```java
Iterable
   ↓
Collection
   ↓
Queue
```
So **Queue is an interface** that extends `Collection`.

### Why Queue Interface exists

- To handle **ordered processing**
- Used when **insertion and removal order matters**
- Common in:
    
    - Task scheduling
    - Multithreading
    - Producer–Consumer problems
    - BFS (Graph traversal)

### Core Queue Interfaces & Implementations

####  Queue (Main Interface)
Defines standard queue behavior.
####  Deque (Double Ended Queue)
Allows insertion/removal at **both ends**.

##### `PriorityQueue`

- **Does NOT follow FIFO**
- Elements ordered by **priority (natural order / comparator)**
```java
import java.util.*;

public class PriorityQueueDemo {
    public static void main(String[] args) {
        Queue<Integer> pq = new PriorityQueue<>();

        pq.add(30);
        pq.add(10);
        pq.add(20);

        System.out.println(pq.poll()); // 10
        System.out.println(pq.poll()); // 20
        System.out.println(pq.poll()); // 30
    }
}
```
Used in **Dijkstra, scheduling, heaps**

##### `ArrayDeque`

- Faster than `Stack` and `LinkedList` 
- Can act as **Queue + Stack**
- No capacity restriction

```java
Deque<Integer> dq = new ArrayDeque<>();

dq.addLast(10);   // enqueue
dq.addLast(20);
dq.addFirst(5);   // front insert

System.out.println(dq.removeFirst()); // 5
System.out.println(dq.removeLast());  // 20
```
Preferred implementation in real projects

#### `LinkedList` (as Queue)

- Implements **Queue + Deque**
- Slower than `ArrayDeque`
```java
Queue<String> q = new LinkedList<>();

q.offer("A");
q.offer("B");
q.offer("C");

System.out.println(q.poll()); // A
System.out.println(q.peek()); // B
```

#### Queue Methods (VERY IMPORTANT)
| Method      | Description                         |
| ----------- | ----------------------------------- |
| `add(e)`    | Insert (exception if fails)         |
| `offer(e)`  | Insert (returns false if fails)     |
| `remove()`  | Remove head (exception if empty)    |
| `poll()`    | Remove head (returns null if empty) |
| `element()` | View head (exception if empty)      |
| `peek()`    | View head (returns null if empty)   |
#### Queue vs Deque (Quick Compare)
| Feature          | Queue | Deque |
| ---------------- | ----- | ----- |
| FIFO             | Yes   | Yes   |
| Insert both ends | ❌     | ✅     |
| Used as Stack    | ❌     | ✅     |
