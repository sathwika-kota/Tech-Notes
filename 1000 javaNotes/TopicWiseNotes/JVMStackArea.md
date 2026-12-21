 The Java Virtual Machine (JVM) executes Java programs and manages multiple memory areas.
 One of these memory areas is the Stack Area.
 The Stack Area is used to store method execution information.

### Thread-wise Stack

1. Each thread in Java has its own stack, called the Run-Time Stack.
2. The stack is created when the thread starts.
3. Stack memory need not be contiguous.
 4. Stack data is thread-specific, ensuring thread safety for local  variables.
 5. When a thread terminates, its stack is destroyed by the JVM.

### Stack Frames (Activation Records)

1. Each entry in the stack is called a Stack Frame or Activation Record.
2. A new stack frame is created for every method call.
3. Stack frames are managed using push and pop operations.

### Each stack frame stores:

1.Method call information
2.Local variables
3.Method parameters
4.Return address

### Working of JVM Stack :

1. When a method is called, a new stack frame is pushed onto the stack.
2. The JVM executes the method using data inside that stack frame.
3. After method execution completes, the stack frame is popped.
4. Control returns to the calling method.
5. After all method calls finish, the stack becomes empty.

```java
class Geeks {
    public static int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        int ans = add(5, 5);
        System.out.println("Answer: " + ans);
    }
}
```

#### Execution steps:

Stack frame for main() is created.
add() is called → new stack frame is created.
add() executes and returns the result.
add() stack frame is removed.
Control returns to main().

### Stack Frame Structure :

#### Each stack frame consists of three parts:

1.Local Variable Array (LVA)
2.Operand Stack (OS)
3.Frame Data (FD)

### Local variable Array :

##### What is the Local Variable Array?
1. Each method call creates a stack frame.
2. Inside that frame, local variables are stored in a Local Variable Array.
##### The array is :
   1. Zero-based → index starts from 0.
   2. Fixed at compile time.
   3. Stores method parameters + local variables.
###### Slot Size Rule: 
  
1. The array is made of slots.
  2.Each slot = 4 bytes (32 bits).
###### How different Data-Types are stored : 
 1.  int , float , reference , byte , short , char  => 1 slot used .
 2.    long , Double => 2 slots used .
 3. boolean => jvm dependent (usually 1 slot).
###### Boolean Special Case: 
JVM does not mandate how boolean is stored.
###### Most JVMs use:
1. 1 slot (4 bytes)
2. Internally often treated as int (0 or 1).
###### Parameter Placement Rule :
1.Method parameters are stored first.
2.Stored in declaration order.
3.After parameters → local variables follow.

![[Operand&FD.png]]
