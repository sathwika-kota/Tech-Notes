# Multi-threading Basics (CPU, Core, Program, Process, Thread)

### CPU & Core

- **CPU** → The brain of the computer
- **Core** → One CPU can have multiple cores → real parallel execution
### Program vs Process vs Thread

| Term    | Meaning                                              |
| ------- | ---------------------------------------------------- |
| Program | A file on disk (e.g., `.java`, `.exe`)               |
| Process | A running instance of a program (has its own memory) |
| Thread  | A lightweight unit inside a process                  |
 **One process can have multiple threads sharing the same memory**
### Multitasking
- **Process-based**: Multiple applications running
- **Thread-based**: Multiple tasks inside the same application

# Multithreading in Java

Java supports multithreading via:
- `java.lang.Thread`
- `java.lang.Runnable`
 Java uses **time-slicing + CPU cores** to run threads concurrently.
 
Why multithreading?
- Better CPU utilization
- Faster execution
- Responsive applications (UI, servers)

#### Creating Threads in Java
##### Method 1: Extending `Thread` class
```java
class MyThread extends Thread {

    public void run() {
        System.out.println(
            "Thread running: " + Thread.currentThread().getName()
        );
    }
}

public class Main {

    public static void main(String[] args) {
        MyThread t1 = new MyThread();
        t1.start(); // NOT run()
    }
}

```
⚠️ `start()` creates a new thread  
❌ Calling `run()` directly = normal method call

##### Method 2: Implementing `Runnable` (BEST PRACTICE)
```java
class MyTask implements Runnable {

    public void run() {
        System.out.println(
            "Runnable running: " + Thread.currentThread().getName()
        );
    }
}

public class Main {

    public static void main(String[] args) {
        Thread t1 = new Thread(new MyTask());
        t1.start();
    }
}

```

# Thread vs Runnable (INTERVIEW FAVORITE)3

|Thread|Runnable|
|---|---|
|Extends class|Implements interface|
|No inheritance left|Supports inheritance|
|Less flexible|More flexible|
|Not recommended|Recommended|

✅ **Always prefer Runnable**

[[ThreadLifeCycle]]
[[ThreadClass&ThreadMethods]]
[[PriotityThreads]]
[[CommonMethodsinThreads]]
[[RaceAroundCondition]]
[[Synchronization]]
[[Inter-Thread Communication]]
[[Deadlock]]
[[Volatile]]
[[Atomic Classes]]
[[JavaConcurrency]]
[[Executor FrameWork]]
[[locksAPI]]
[[Concurrent Collections]]
[[Thread Co-ordination Utilities]]
[[Asynchronomous Prog]]
[[Thread Safety]]



