#### What is Synchronization?

**Synchronization = controlling access to shared data in a multithreaded environment.**
When **multiple threads** access **the same resource**, synchronization ensures:

- **Only one thread executes critical code at a time**
- **Data consistency**
- **No race conditions**
#### Without synchronization ❌ (problem)
```JAVA
class Counter {
    int count = 0;

    void increment() {
        count++;   // NOT atomic
    }
}
```
Multiple threads can read the same value → increment → overwrite → **wrong result**

### Why do we need Synchronization?

Because **`count++` is NOT atomic**. It actually does:
1. Read `count`
2. Increment
3. Write back
Two threads can interleave these steps.

### How Synchronization Works Internally

- Java uses **monitor locks**
- Every object has **one lock**
- `synchronized` = **acquire lock → execute → release lock**
✔ Only **one thread per lock**

### Types of Synchronization in Java

#### 1️ Synchronized Method
#### 2️ Synchronized Block
#### 3️ Static Synchronization
#### 4️ Inter-thread Communication (wait/notify)

### Synchronized Method
##### Example :
```JAVA
class Counter {
    int count = 0;

    synchronized void increment() {
        count++;
    }
}
```
#### What does this mean?
- Lock is on **current object (`this`)**
- Only **one thread per object** can execute this method
✔ Simple  
❌ Locks entire method (less efficient)

### Synchronized Block (Recommended)

##### Example :
```JAVA
class Counter {
    int count = 0;

    void increment() {
        synchronized(this) {
            count++;
        }
    }
}
```
#### Why better?
- Locks **only critical section**
    - Better **performance**
- More **control**
✔ Fine-grained locking  
✔ Best practice

#### Difference: Method vs Block

| Feature     | Synchronized Method | Synchronized Block |
| ----------- | ------------------- | ------------------ |
| Lock Scope  | Whole method        | Only block         |
| Flexibility | Less                | More               |
| Performance | Slower              | Faster             |
| Recommended | ❌                   | ✔                  |
#### Locking Different Objects
##### Lock on specific object
```JAVA
class Test {
    private final Object lock = new Object();

    void work() {
        synchronized(lock) {
            System.out.println("Thread safe");
        }
    }
}
```

```java
class Test {

    private final Object lock = new Object();

    void work() {
        synchronized (lock) {
            System.out.println(Thread.currentThread().getName() + " entered critical section");
            try {
                Thread.sleep(500); // simulate work
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            System.out.println(Thread.currentThread().getName() + " leaving critical section");
        }
    }
}

class MyThread extends Thread {

    Test test;

    MyThread(Test test, String name) {
        super(name);
        this.test = test;
    }

    public void run() {
        test.work();
    }
}

public class Main {
    public static void main(String[] args) {

        Test test = new Test();

        Thread t1 = new MyThread(test, "Thread-1");
        Thread t2 = new MyThread(test, "Thread-2");

        t1.start();
        t2.start();
    }
}
```

✔ Used when you don’t want to lock entire object

#### Static Synchronization
Static synchronized method :
```JAVA
class Counter {
    static int count = 0;

    static synchronized void increment() {
        count++;
    }
}
```

```java
class Counter {
    static int count = 0;

    // Class-level lock
    static synchronized void increment() {
        count++;
    }
}

class MyThread extends Thread {

    public void run() {
        for (int i = 0; i < 1000; i++) {
            Counter.increment();  // static method call
        }
    }
}

public class Main {
    public static void main(String[] args) throws Exception {

        Thread t1 = new MyThread();
        Thread t2 = new MyThread();

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println("Final Count = " + Counter.count);
    }
}
```

##### What gets locked?
- **Class-level lock** (`Counter.class`)
- Shared across **all objects**
    ✔ Used for static data

#### Instance vs Static Synchronization
| Type                | Lock                      |
| ------------------- | ------------------------- |
| synchronized method | Object (`this`)           |
| static synchronized | Class (`ClassName.class`) |
##### Real Multi-threaded Example
```JAVA
class Counter {
    int count = 0;

    synchronized void increment() {
        count++;
    }
}

class MyThread extends Thread {
    Counter c;

    MyThread(Counter c) {
        this.c = c;
    }

    public void run() {
        for(int i = 0; i < 1000; i++) {
            c.increment();
        }
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        Counter c = new Counter();

        Thread t1 = new MyThread(c);
        Thread t2 = new MyThread(c);

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println(c.count); // Always 2000
    }
}
```
✔ Correct result every time
#### What Synchronization Solves & What It Doesn’t
###### ✔ Solves
- Race condition
- Data inconsistency
##### ❌ Does NOT solve
- Deadlock
- Thread starvation
- Performance bottlenecks

### Common Mistakes ❌
#### ❌ Synchronizing too much
```java
synchronized void method() {
    // heavy logic
}
```
#### ❌ Synchronizing wrong object
```java
synchronized(new Object()) { } // useless
```
Each thread gets a new lock → no sync

#### When to Use Synchronization?
✔ Shared mutable data  
✔ Multiple threads  
✔ Write operations

❌ Single thread  
❌ Read-only data

