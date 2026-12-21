#### `sleep() — Pause the current thread`
##### What it does

Pauses current thread for given time
Does NOT release any lock
Throws InterruptedException

###### Syntax
```java
Thread.sleep(milliseconds);
```

```java
class SleepDemo {
    public static void main(String[] args) throws InterruptedException {
        System.out.println("Start");

        Thread.sleep(2000); // pause for 2 seconds

        System.out.println("End");
    }
}
```

### Key Points (Interview)

- Static method
- Affects **current thread only**
- Used for delays, retries, polling

# `yield()` — _Give chance to other threads_

###  What it does

- Tells scheduler:  
    _“I’m okay to pause if others want CPU”_
- **No guarantee** another thread will run
- Thread may continue immediately
```java
Thread.yield();
```

```java
class YieldDemo extends Thread {
    public void run() {
        for (int i = 1; i <= 3; i++) {
            System.out.println(Thread.currentThread().getName() + " running");
            Thread.yield();
        }
    }

    public static void main(String[] args) {
        YieldDemo t1 = new YieldDemo();
        YieldDemo t2 = new YieldDemo();

        t1.start();
        t2.start();
    }
}
```

### Key Points

- **Hint only**, not command
- OS dependent
- Used for performance tuning (rare)

# `join()` — _Wait for another thread to finish_

###  What it does

- Makes **current thread wait**
- Until **another thread completes**
- Used to maintain execution order
```java
thread.join();
```

```java
class JoinDemo extends Thread {
    public void run() {
        System.out.println("Child thread started");
        try {
            Thread.sleep(2000);
        } catch (Exception e) {}
        System.out.println("Child thread finished");
    }

    public static void main(String[] args) throws InterruptedException {
        JoinDemo t = new JoinDemo();
        t.start();

        t.join(); // main waits here

        System.out.println("Main thread resumes");
    }
}
```

###  Key Points

- Causes **blocking**
- Common in real projects
- Ensures dependency completion


# One-Line Memory Trick
- **sleep** → _Pause me_
- **yield** → _Others may go_ 
- **join** → _Wait for you