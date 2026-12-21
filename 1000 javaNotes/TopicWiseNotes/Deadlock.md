### What is a Deadlock?

> **Deadlock** occurs when **two or more threads are permanently blocked**,  
> each waiting for a lock held by the other.
##### Result:
- Program **does not crash**
- CPU usage may be low
- Threads are **stuck forever**

### Core Cause: Circular Lock Dependency
#### ❌ Meaning
Thread A holds **Lock 1** and waits for **Lock 2**  
Thread B holds **Lock 2** and waits for **Lock 1**
➡️ **Circular wait → DEADLOCK**

### ❌ Deadlock Example (Classic & MUST-KNOW)
#### ❗ Two locks + two threads
```java
class DeadlockDemo {

    static final Object LOCK1 = new Object();
    static final Object LOCK2 = new Object();

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {
            synchronized (LOCK1) {
                System.out.println("Thread-1 acquired LOCK1");

                try { Thread.sleep(100); } catch (Exception e) {}

                synchronized (LOCK2) {
                    System.out.println("Thread-1 acquired LOCK2");
                }
            }
        });

        Thread t2 = new Thread(() -> {
            synchronized (LOCK2) {
                System.out.println("Thread-2 acquired LOCK2");

                try { Thread.sleep(100); } catch (Exception e) {}

                synchronized (LOCK1) {
                    System.out.println("Thread-2 acquired LOCK1");
                }
            }
        });

        t1.start();
        t2.start();
    }
}
```
##### What Happens?
```java
Thread-1 → LOCK1 → waiting for LOCK2
Thread-2 → LOCK2 → waiting for LOCK1
```
 **Both wait forever → DEADLOCK**

### Conditions Required for Deadlock (Interview GOLD)

Deadlock occurs **ONLY if all 4 exist**:

1️ Mutual Exclusion (locks are exclusive)  
2️ Hold and Wait (thread holds one lock, waits for another)  
3️ No Preemption (lock cannot be forced away)  
4️ **Circular Wait** ← MAIN CAUSE

Break **any one** → no deadlock.

### Deadlock Prevention Techniques

#### 1️ Lock Ordering (BEST & MOST USED)
##### ✔ Idea

> **All threads must acquire locks in the SAME ORDER**
####  Fixed order: LOCK1 → LOCK2

##### ✅ Deadlock-Free Code
```java
class LockOrdering {

    static final Object LOCK1 = new Object();
    static final Object LOCK2 = new Object();

    static void method1() {
        synchronized (LOCK1) {
            System.out.println("Thread-1 acquired LOCK1");
            synchronized (LOCK2) {
                System.out.println("Thread-1 acquired LOCK2");
            }
        }
    }

    static void method2() {
        synchronized (LOCK1) { // SAME ORDER
            System.out.println("Thread-2 acquired LOCK1");
            synchronized (LOCK2) {
                System.out.println("Thread-2 acquired LOCK2");
            }
        }
    }

    public static void main(String[] args) {
        new Thread(LockOrdering::method1).start();
        new Thread(LockOrdering::method2).start();
    }
}
```
##### Why it works?
- No circular dependency
- One thread waits **without holding conflicting lock**
 **Interview Tip**:
> “Deadlock is impossible if lock ordering is consistent.”

### Avoid Nested Locks (Simplest)

#### ❌ Problem
```java
synchronized (A) {
    synchronized (B) {
        // risky
    }
}
```
✔ Solution: Reduce lock scope
```java
synchronized (A) {
    // work
}

synchronized (B) {
    // work
}
```
##### Why?
- No thread holds **multiple locks**
- Circular wait eliminated
    Best for **simple logic**

### Timeout Locks (Advanced / Professional)
Use **`ReentrantLock.tryLock()`** with timeout.
#### ✔ Idea
If lock is not available → **give up instead of waiting forever**

##### Deadlock-Free with Timeout
```java
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;
import java.util.concurrent.TimeUnit;

class TimeoutDeadlockPrevention {

    static Lock lock1 = new ReentrantLock();
    static Lock lock2 = new ReentrantLock();

    static void work() {

        try {
            if (lock1.tryLock(1, TimeUnit.SECONDS)) {
                System.out.println("Lock1 acquired");

                if (lock2.tryLock(1, TimeUnit.SECONDS)) {
                    try {
                        System.out.println("Lock2 acquired");
                        System.out.println("Work done safely");
                    } finally {
                        lock2.unlock();
                    }
                } else {
                    System.out.println("Could not acquire Lock2");
                }

                lock1.unlock();
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }

    public static void main(String[] args) {
        new Thread(TimeoutDeadlockPrevention::work).start();
        new Thread(TimeoutDeadlockPrevention::work).start();
    }
}
```
##### Why this works?

- Thread **waits only for a fixed time**
- Prevents infinite blocking
- Used in **real production systems**
##### Interview keyword:
> “Timeout-based locking avoids deadlock by breaking circular wait.”