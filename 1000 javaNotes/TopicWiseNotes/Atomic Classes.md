# What is **Atomicity**?

### **Atomicity = “All or Nothing”**

> An atomic operation **cannot be broken, paused, or interleaved** with another thread.

Either:
- it completes **fully**, or
- it **doesn’t happen at all**
No **half-done** state is visible.

## Real-life analogy (simple but accurate)

### ATM withdrawal 

- Check balance
- Deduct money
- Dispense cash
If power goes off **in between**, the transaction is rolled back.

✔ You don’t lose money  
✔ Bank doesn’t lose money

That transaction is **atomic**.

#### ❌ Non-atomic operation (Programming analogy)
```java
count++;
```
Looks like **one line**, but it is **NOT atomic**.
#### What actually happens inside JVM
```java
count++;
```

Is broken into **3 steps**:
```java
1. READ   count from memory
2. ADD    1 to the value
3. WRITE  result back to memory
```
⚠️ Between these steps, **another thread can interfere**.

### Core Problem: **Race Condition**
Two threads modify the same variable **at the same time**.

❌ Non-Atomic Code Example (Broken)
```java
class NonAtomicExample {
    static int count = 0;

    public static void main(String[] args) throws Exception {

        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 10000; i++) {
                count++;
            }
        });

        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 10000; i++) {
                count++;
            }
        });

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println("Final count = " + count);
    }
}
```
❓ Expected:
```java
Final count = 20000

```
❌ Actual (varies):
```java
Final count = 15432
Final count = 18765
```

### Why this fails (Step-by-step)

Assume `count = 5`
```java
Thread T1 reads 5
Thread T2 reads 5
Thread T1 adds 1 → 6
Thread T2 adds 1 → 6
Thread T1 writes 6
Thread T2 writes 6
```
❌ One increment is **lost**

This is a **violation of atomicity**.

### ❗ Important Truth

> ❌ Even `volatile int count` is **NOT atomic**

`volatile` only guarantees **visibility**, NOT atomicity.

# How to achieve Atomicity

There are **3 correct ways**.

#### 1️`synchronized` (Lock-based atomicity)

```java
class SynchronizedAtomic {
    static int count = 0;

    synchronized static void increment() {
        count++;
    }

    public static void main(String[] args) throws Exception {

        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 10000; i++) {
                increment();
            }
        });

        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 10000; i++) {
                increment();
            }
        });

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println("Final count = " + count);
    }
}

```

✔ Why this works?

    Only one thread enters increment() at a time

    Read + Add + Write happen as one unit

✔ Atomic
✔ Safe
❌ Slower (lock overhead)

### 2️`AtomicInteger` (Lock-free atomicity)
```java
import java.util.concurrent.atomic.AtomicInteger;

class AtomicIntegerExample {
    static AtomicInteger count = new AtomicInteger(0);

    public static void main(String[] args) throws Exception {

        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 10000; i++) {
                count.incrementAndGet();
            }
        });

        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 10000; i++) {
                count.incrementAndGet();
            }
        });

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println("Final count = " + count.get());
    }
}
```

✔ Why this works?

    Uses CPU CAS (Compare-And-Swap)

    JVM retries until update succeeds

    No lock, no blocking

✔ Atomic
✔ Fast
✔ Modern & preferred

### Atomic operations that are **already atomic**

Some operations are **naturally atomic**:
```java
volatile boolean flag = true;
flag = false;   // atomic
```

```java
int x = 10;     // atomic write
int y = x;      // atomic read
```
⚠️ Only single read or write, NOT compound operations.

#### ❌ NOT atomic (very important)
```java
count++;
count = count + 1;
i += 5;
list.add(x);
```
All of these are **multiple steps**.

#  Golden Rule (MEMORIZE)

> **Atomicity is about compound operations.**  
> If an operation involves **read → modify → write**, it is **NOT atomic** unless protected.