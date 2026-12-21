`wait()` • `notify()` • `notifyAll()`

### What is Inter-Thread Communication?
 **Inter-Thread Communication** is a mechanism where  
**one thread pauses its execution until another thread signals it to continue**.

This is **NOT** about speed.  
This is about **coordination** between threads.
### Real-life analogy 
- One person **waits**
- Another person **does some work**
- Then **informs** the waiting person to continue

#### Why do we need `wait()` / `notify()`?

Suppose:
- Thread A needs **data**
 - Thread B produces **data**
##### ❌ Bad approach:  
Thread A keeps checking in a loop (busy waiting)

✅ Correct approach:
- Thread A → `wait()`
- Thread B → produce data → `notify()`

#### Very Important Rules (EXAM + INTERVIEW )
##### ❗ Rule 1: They belong to `Object` class
```java
wait()
notify()
notifyAll()
```
✔ Not in `Thread` class  
✔ Because **every object can be used as a lock**

##### ❗ Rule 2: Must be called inside `synchronized`
```java
synchronized(obj) {
    obj.wait();
}
```
❌ Otherwise → `IllegalMonitorStateException`

#### ❗ Rule 3: `wait()` releases the lock
#### ❗ Rule 4: `notify()` does NOT release the lock immediately
This difference is **CRITICAL**.

## What exactly happens internally?

### `wait()`

- Thread **releases the lock**
- Thread goes to **WAITING state**
- Thread sleeps until someone calls `notify()` or `notifyAll()`
### `notify()`

- Wakes **ONE** waiting thread
- That thread **cannot run immediately**
- It must **re-acquire the lock**
### `notifyAll()`

- Wakes **ALL waiting threads**    
- Only **one gets the lock**
 - Others wait again

### SIMPLE & CLASSIC EXAMPLE
#### Producer–Consumer (BEST WAY TO LEARN THIS)

```java
class SharedData {
    private int data;
    private boolean hasData = false;

    // Producer
    synchronized void produce(int value) {
        while (hasData) {
            try {
                wait();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }

        data = value;
        hasData = true;
        System.out.println("Produced: " + data);

        notify();  // wake consumer
    }

    // Consumer
    synchronized void consume() {
        while (!hasData) {
            try {
                wait();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }

        System.out.println("Consumed: " + data);
        hasData = false;

        notify();  // wake producer
    }
}

```

Producer Thread
```java
class Producer extends Thread {
    SharedData shared;

    Producer(SharedData shared) {
        this.shared = shared;
    }

    public void run() {
        for (int i = 1; i <= 5; i++) {
            shared.produce(i);
        }
    }
}
```

Consumer thread
```java
class Consumer extends Thread {
    SharedData shared;

    Consumer(SharedData shared) {
        this.shared = shared;
    }

    public void run() {
        for (int i = 1; i <= 5; i++) {
            shared.consume();
        }
    }
}
```

Main.java
```java
public class InterThreadDemo {
    public static void main(String[] args) {
        SharedData shared = new SharedData();

        Producer p = new Producer(shared);
        Consumer c = new Consumer(shared);

        p.start();
        c.start();
    }
}
```

OUTPUT (Order may vary slightly) :
```java
Produced: 1
Consumed: 1
Produced: 2
Consumed: 2
Produced: 3
Consumed: 3
...
```
✔ Perfect coordination  
✔ No busy waiting  
✔ No data corruption

## Why `while` instead of `if`? (VERY IMPORTANT ⚠️)

❌ Wrong:
```java
if (!hasData) {
    wait();
}
```
✅ Correct:
```java
while (!hasData) {
    wait();
}
```
### Reason:

- Threads can wake up **without notification** (spurious wakeups)
- `while` re-checks the condition
     **This is a MUST in real Java code**

`notify()` vs `notifyAll()`

|Aspect|notify()|notifyAll()|
|---|---|---|
|Wakes|One thread|All waiting threads|
|Performance|Faster|Slower|
|Safety|Risky with many threads|Safer|
### Rule of thumb:

- **Single producer–consumer** → `notify()`
- **Multiple threads** → `notifyAll()`