A race condition happens when multiple threads access and modify shared data at the same time, and the final result depends on the timing of thread execution.

⚠️ Timing is uncontrolled → **wrong output**.

### Real-Life Analogy (quick)

- Two people updating the **same bank account balance**
- Both read balance = 1000
- Both add 500
- Both write back 1500  
     **Correct answer should be 2000, but result is 1500**
That’s a **race condition**.

```java
class Counter {
    int count = 0;   // shared resource

    void increment() {
        count++;     // NOT atomic
    }
}

public class RaceConditionDemo {
    public static void main(String[] args) throws Exception {

        Counter counter = new Counter();

        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 1000; i++) {
                counter.increment();
            }
        });

        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 1000; i++) {
                counter.increment();
            }
        });

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println(counter.count);
    }
}
```

### Expected vs Actual Output

| Expected | Actual (varies)                |
| -------- | ------------------------------ |
| 2000     | 1743 / 1891 / 1998 / 2000/ etc |
## WHY does this happen?
###### `count++` is NOT a single operation
Internally:
```java
count++  ==>
1. read count
2. add 1
3. write back
```

##### Thread Interleaving Example :
```java
Thread 1 reads count = 5
Thread 2 reads count = 5
Thread 1 writes 6
Thread 2 writes 6   ❌ lost update
```

A race condition occurs when two or more threads access shared mutable data concurrently, and at least one thread modifies it, leading to unpredictable results.

##### synchronized
```java
class Counter {
    int count = 0;

    synchronized void increment() {
        count++;
    }
}
```
Now:
- Only **one thread** enters `increment()` at a time
- No interleaving
- Output = **2000 always**

##### AtomicInteger
```java
import java.util.concurrent.atomic.AtomicInteger;

class Counter {
    AtomicInteger count = new AtomicInteger(0);

    void increment() {
        count.incrementAndGet();
    }
}
```
✔ Lock-free  
✔ Thread-safe  
✔ Interview favorite

## What does NOT fix race condition?

| ❌ Wrong idea         | Why                          |
| -------------------- | ---------------------------- |
| `volatile int count` | Visibility ≠ atomicity       |
| `sleep()`            | Timing hacks don’t fix logic |
| `yield()`            | Still uncontrolled           |

## CORE RULE (Memorize This)

> **Race condition = shared data + multiple threads + write operation + no proper synchronization**

Remove **any one** → race condition gone.