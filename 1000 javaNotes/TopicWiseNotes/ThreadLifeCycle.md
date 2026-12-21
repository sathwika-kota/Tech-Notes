In Java, a **thread** goes through well-defined **states** from creation to completion. Java exposes these states via `Thread.State`.
![[ThreadLifeCylce.png]]
![[threadLifeCycleVisualExample.png]]
## NEW

**What it means:**  
Thread object is created, but `start()` is **not** called yet.
**Key point:**  
No OS thread exists yet.
```java
Thread t = new Thread(() -> {
    System.out.println("Running");
});
System.out.println(t.getState()); // NEW
```

## RUNNABLE

**What it means:**  
Thread is **ready to run** or **actually running** on CPU.

**Important (interview trap):**  
Java does **not** have a separate RUNNING state.  
Both **ready** and **running** are called `RUNNABLE`.
```java
t.start();
System.out.println(t.getState()); // RUNNABLE
```
## BLOCKED

**What it means:**  
Thread is waiting to acquire a **monitor lock** (synchronized lock).
**When it happens:**  
Another thread already owns the lock
```java
class BlockDemo {
    static final Object lock = new Object();

    public static void main(String[] args) {
        Thread t1 = new Thread(() -> {
            synchronized (lock) {
                try { Thread.sleep(3000); } catch (Exception e) {}
            }
        });

        Thread t2 = new Thread(() -> {
            synchronized (lock) {
                System.out.println("Got lock");
            }
        });

        t1.start();
        t2.start();
    }
}
```
`t2` becomes **BLOCKED** until `t1` releases the lock.

## WAITING

**What it means:**  
Thread waits **indefinitely** for another thread’s action.
**Caused by:**

- `wait()`
- `join()` (without timeout)
- `LockSupport.park()`
```java
Thread t1 = new Thread(() -> {
    synchronized (ThreadLife.class) {
        try {
            ThreadLife.class.wait(); // WAITING
        } catch (InterruptedException e) {}
    }
});
```
Wakes up only when:
- `notify()` / `notifyAll()`
- joined thread finishes

## TIMED_WAITING

**What it means:**  
Thread waits for a **fixed amount of time**.

**Caused by:**
- `sleep(time)`
- `wait(time)`
- `join(time)`

```java
Thread t = new Thread(() -> {
    try {
        Thread.sleep(2000); // TIMED_WAITING
    } catch (InterruptedException e) {}
});
t.start();
```

## TERMINATED (Dead)

**What it means:**  
Thread has finished execution.
**Important:**  
A terminated thread **cannot be restarted**

```java
Thread t = new Thread(() -> {
    System.out.println("Done");
});
t.start();
t.join();
System.out.println(t.getState()); // TERMINATED
```

##### Complete Life Cycle Flow (Mental Model)
NEW
 ↓ start()
RUNNABLE
 ↓ lock unavailable
BLOCKED
 ↓ lock acquired
RUNNABLE
 ↓ wait()
WAITING
 ↓ notify()
RUNNABLE
 ↓ sleep(time)
TIMED_WAITING
 ↓ time over
RUNNABLE
 ↓ run() ends
TERMINATED

java :
```java
public class ThreadLifecycleSimple {

    public static void main(String[] args) throws Exception {

        Thread t = new Thread(() -> {
            try {
                Thread.sleep(2000); // TIMED_WAITING
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        });

        // 1️⃣ NEW
        System.out.println("Before start: " + t.getState());

        // 2️⃣ RUNNABLE
        t.start();
        Thread.sleep(100); // give CPU time
        System.out.println("After start: " + t.getState());

        // 3️⃣ TIMED_WAITING
        Thread.sleep(500);
        System.out.println("During sleep: " + t.getState());

        // 4️⃣ TERMINATED
        t.join();
        System.out.println("After completion: " + t.getState());
    }
}
```

java 2 :
```java
public class ThreadLife {

    static final Object lock = new Object();

    public static void main(String[] args) throws Exception {

        Thread t1 = new Thread(() -> {
            synchronized (lock) {
                try {
                    System.out.println("t1 sleeping");
                    Thread.sleep(2000); // TIMED_WAITING
                } catch (InterruptedException e) {}
            }
        });

        Thread t2 = new Thread(() -> {
            synchronized (lock) { // BLOCKED until t1 releases lock
                System.out.println("t2 running");
            }
        });

        System.out.println("State before start: " + t1.getState()); // NEW

        t1.start();
        Thread.sleep(100);
        System.out.println("t1 state: " + t1.getState()); // TIMED_WAITING or RUNNABLE

        t2.start();
        Thread.sleep(100);
        System.out.println("t2 state: " + t2.getState()); // BLOCKED

        t1.join();
        t2.join();

        System.out.println("t1 final state: " + t1.getState()); // TERMINATED
        System.out.println("t2 final state: " + t2.getState()); // TERMINATED
    }
}
```

#### Why is there **NO explicit RUNNING state** in Java Thread Life Cycle?(interview Fav)
Java does **not** provide a separate `RUNNING` state because **Java does not control the CPU scheduler**.  
Thread execution is handled by the **OS**, not the JVM.

So Java **merges**:
- **Ready to run**
- **Actually running on CPU**

into a single state called **`RUNNABLE`**.
### Who controls what?

| Component        | Responsibility                         |
| ---------------- | -------------------------------------- |
| **JVM**          | Thread creation, lifecycle abstraction |
| **OS Scheduler** | CPU time allocation, context switching |
