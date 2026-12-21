### What is Thread Priority?

Thread **priority** tells the **thread scheduler** _which thread is more important_ **when multiple threads are ready to run**.

 Higher priority = **more chances** to get CPU  
 Lower priority = **less chances**

⚠️ **Important:**  
Priority is only a **hint**, **not a guarantee**.  
Actual execution depends on **OS + JVM scheduler**.

### Priority Range in Java

Java supports **3 predefined constants** (internally values 1–10):

|Constant|Value|Meaning|
|---|---|---|
|`Thread.MIN_PRIORITY`|`1`|Least important|
|`Thread.NORM_PRIORITY`|`5`|Default|
|`Thread.MAX_PRIORITY`|`10`|Most important|

**Default priority** of every thread = **5**

### 3️How to Set & Get Priority

#### Methods:
```java
setPriority(int newPriority)
getPriority()
```

```java
class MyThread extends Thread {

    public MyThread(String name) {
        setName(name);
    }

    public void run() {
        System.out.println(
            "Thread Name: " + getName() +
            " | Priority: " + getPriority()
        );
    }
}

public class ThreadPriorityDemo {
    public static void main(String[] args) {

        MyThread t1 = new MyThread("Low Priority Thread");
        MyThread t2 = new MyThread("Normal Priority Thread");
        MyThread t3 = new MyThread("High Priority Thread");

        // Setting priorities
        t1.setPriority(Thread.MIN_PRIORITY);   // 1
        t2.setPriority(Thread.NORM_PRIORITY);  // 5
        t3.setPriority(Thread.MAX_PRIORITY);   // 10

        // Start threads
        t1.start();
        t2.start();
        t3.start();
    }
}

```

Interview Standard :

```java
class Task implements Runnable {
    public void run() {
        System.out.println(
            Thread.currentThread().getName() +
            " | Priority: " +
            Thread.currentThread().getPriority()
        );
    }
}

public class PriorityRunnableDemo {
    public static void main(String[] args) {

        Thread t1 = new Thread(new Task(), "Thread-A");
        Thread t2 = new Thread(new Task(), "Thread-B");

        t1.setPriority(8);
        t2.setPriority(3);

        t1.start();
        t2.start();
    }
}

```

### 6️ Invalid Priority ❌

If you try this:
```java
t1.setPriority(11);
```
 Runtime Exception:
 ```java 
 java.lang.IllegalArgumentException
 ```
 Priority must be **1 to 10 only**.

### Interview Question
#### Does Priority Control Execution Order?

NO.

Java does not guarantee:
Which thread runs first
How long it runs

Priority only influences scheduling, not control it.