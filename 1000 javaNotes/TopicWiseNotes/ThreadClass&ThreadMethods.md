##### Important Methods:
Thread.currentThread().getName();
Thread.currentThread().setName("Worker");
Thread.sleep(1000);
Thread.yield();
Thread.currentThread().interrupt();
t.join();
t.isAlive();
t.getState();

#### Code
```java
class ThreadMethodsDemo {

    public static void main(String[] args) {

        // Create a thread using lambda
        Thread t = new Thread(() -> {
            try {
                // 1️⃣ getName()
                System.out.println("Thread Name: " + Thread.currentThread().getName());

                // 2️⃣ setName()
                Thread.currentThread().setName("Worker");
                System.out.println("New Thread Name: " + Thread.currentThread().getName());

                // 3️⃣ sleep()
                System.out.println("Thread sleeping for 1 second...");
                Thread.sleep(1000);

                // 4️⃣ yield()
                System.out.println("Thread yielding...");
                Thread.yield();

                // 5️⃣ interrupt()
                Thread.currentThread().interrupt();
                System.out.println("Is thread interrupted? " +
                        Thread.currentThread().isInterrupted());

            } catch (InterruptedException e) {
                System.out.println("Thread interrupted during sleep");
            }
        });

        // Start thread
        t.start();

        try {
            // 6️⃣ join()
            t.join();   // main thread waits till t finishes
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        // 7️⃣ isAlive()
        System.out.println("Is thread alive? " + t.isAlive());

        // 8️⃣ getState()
        System.out.println("Thread state: " + t.getState());
    }
}
```
