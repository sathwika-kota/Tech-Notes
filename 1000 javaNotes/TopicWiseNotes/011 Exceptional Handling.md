### Types of Errors in Java
#### Syntax Errors (Compile-time errors)

Errors due to **wrong Java syntax**  
 Caught by **compiler**
 ```java
 public class SyntaxErrorDemo {
    public static void main(String[] args) {
        int a = 10
        System.out.println(a);
    }
}
 ```
 
 Error: `; expected`
➡ Program **won’t compile**

#### Logical Errors

 Program **runs fine**  
 Output is **wrong**  
 Compiler & JVM **won’t complain**

```java
public class LogicalErrorDemo {
    public static void main(String[] args) {
        int a = 10;
        int b = 5;

        System.out.println(a - b); // Logical mistake, wanted addition
    }
}
```

⚠️ Output is wrong, but **no exception**

### Runtime Errors (Exceptions)

 Error occurs **while program is running**  
 Program **crashes if not handled**
 
```java
public class RuntimeErrorDemo {
    public static void main(String[] args) {
        int a = 10;
        int b = 0;

        System.out.println(a / b); // ArithmeticException
    }
}

```
JVM throws an **exception object**

## What Is an Exception?

An **exception is an object**  
Created by JVM when runtime error occurs  
**Disrupts normal flow** of program

```java
System.out.println("Before exception");
int x = 10 / 0;   // exception occurs here
System.out.println("After exception"); // ❌ never executes
```
#### Exception Handling using try–catch
```java
try {
    // risky code
} catch (ExceptionType e) {
    // handling code
}
```
##### Example: ArithmeticException
```java
public class TryCatchDemo {
    public static void main(String[] args) {

        try {
            int a = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero");
        }

        System.out.println("Program continues...");
    }
}
```
✅ Program **does not crash**  
✅ Normal flow continues

#### Printing Exception Object & toString()
```java
catch (ArithmeticException e) {
    System.out.println(e);
}
```
Output:
```java
java.lang.ArithmeticException: / by zero
```
### ❓ Why not memory address?

Because **Throwable class overrides `toString()`**
*Internally:*
```java
public String toString() {
    return className + ": " + message;
}
```
So:
- `e` → meaningful message
- Not random address like normal object

### Exception Hierarchy
Object
 └── Throwable
      ├── Error
      └── Exception
           ├── RuntimeException (Unchecked)
           │     ├── ArithmeticException
           │     ├── NullPointerException
           │     └── ArrayIndexOutOfBoundsException
           └── Checked Exceptions
                 └── IOException
                       └── FileNotFoundException
#### Catching Parent Exception
```java
try {
    int a = 10 / 0;
} catch (RuntimeException e) {
    System.out.println("Runtime exception caught");
}
```
✔ Catches **ArithmeticException**
### ⚠️ Order of catch blocks (Interview question!)

❌ WRONG:
```java
try {
    int a = 10 / 0;
} catch (Exception e) {
    System.out.println("Exception");
} catch (ArithmeticException e) { // ❌ unreachable
    System.out.println("Arithmetic");
}
```

✅ CORRECT:

```java
try {
    int a = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Arithmetic");
} catch (Exception e) {
    System.out.println("Exception");
}
```
➡ **Specific → General**
### Multiple Catch Blocks
```java
try {
    int[] arr = new int[3];
    System.out.println(arr[5]);
} catch (ArithmeticException e) {
    System.out.println("Arithmetic error");
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Array index error");
} catch (Exception e) {
    System.out.println("General exception");
}
```

## Stack Trace (Deep Understanding)

### What is Stack Trace?

Snapshot of **method calls**  
Shows **where error happened**  
Shows **how it propagated**

```java
public class StackTraceDemo {

    static void methodA() {
        methodB();   // calls methodB
    }

    static void methodB() {
        int a = 10 / 0;   // ArithmeticException occurs here
    }

    public static void main(String[] args) {

        try {
            methodA();   // exception originates from here indirectly
        } catch (Exception e) {

            System.out.println("Exception caught in main()");
            System.out.println("----- Stack Trace -----");

            e.printStackTrace(); // prints full call stack
        }

        System.out.println("Program continues after exception handling");
    }
}
```

#### Printing Stack Trace
```java
catch (Exception e) {
    e.printStackTrace();
}
```

## Checked vs Unchecked Exceptions

### Unchecked Exceptions

✔ Compiler **does not force handling**

Examples:
- ArithmeticException
- NullPointerException
- ArrayIndexOutOfBoundsException
```java
int a = 10 / 0; // compiles fine
```

### Checked Exceptions

❌ Compiler **forces handling**
Example: FileNotFoundException
```java
FileReader fr = new FileReader("abc.txt"); // ❌ compile error
```

#### Proper Handling :
```java
import java.io.*;

public class CheckedExceptionDemo {
    public static void main(String[] args) {
        try {
            FileReader fr = new FileReader("abc.txt");
        } catch (FileNotFoundException e) {
            System.out.println("File not found");
        }
    }
}
```

## throws Keyword

 Used in **method signature**  
 Passes responsibility to caller
 ```java
 import java.io.*;

class ThrowsDemo {

    static void readFile() throws FileNotFoundException {
        FileReader fr = new FileReader("abc.txt");
    }

    public static void main(String[] args) {
        try {
            readFile();
        } catch (FileNotFoundException e) {
            System.out.println("Handled in main");
        }
    }
}
 ```

## throw Keyword

Used to **manually throw exception**

```java
public class ThrowDemo {
    public static void main(String[] args) {

        int age = 15;

        if (age < 18) {
            throw new ArithmeticException("Not eligible to vote");
        }

        System.out.println("Eligible");
    }
}
```
Programmer-created exception

## finally Block

 Always executes  
 Used for **cleanup**

```java
public class FinallyDemo {
    public static void main(String[] args) {

        try {
            int a = 10 / 0;
        } catch (Exception e) {
            System.out.println("Exception handled");
        } finally {
            System.out.println("Always executed");
        }
    }
}
```
✔ Executes even if exception occurs  
✔ Executes even if exception is NOT caught

## Try-with-resources (Java 7+)

Automatically closes resources  
Resource must implement `AutoCloseable`

#### Without try-with-resources (bad)
```java
FileReader fr = null;
try {
    fr = new FileReader("abc.txt");
} catch (Exception e) {
    e.printStackTrace();
} finally {
    try {
        fr.close();
    } catch (Exception e) {}
}
```

#### With try-with-resources (BEST)
```java
import java.io.*;

public class TryWithResourcesDemo {
    public static void main(String[] args) {

        try (FileReader fr = new FileReader("abc.txt")) {
            System.out.println("File opened");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

✔ No `finally`  
✔ No `close()`  
✔ Safe & clean

## Custom Exceptions

 Create **your own exception**  
 Extend `Exception` or `RuntimeException`
#### Custom Checked Exception
```java
class InvalidAgeException extends Exception {
    InvalidAgeException(String msg) {
        super(msg);
    }
}
```

#### Using Custom Exception
```java
public class CustomExceptionDemo {

    static void checkAge(int age) throws InvalidAgeException {
        if (age < 18) {
            throw new InvalidAgeException("Age must be 18+");
        }
    }

    public static void main(String[] args) {
        try {
            checkAge(15);
        } catch (InvalidAgeException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

##### Final Interview-Level Summary
| Concept            | Key Point                          |
| ------------------ | ---------------------------------- |
| Error Types        | Syntax, Logical, Runtime           |
| Exception          | Object thrown at runtime           |
| try-catch          | Handles exceptions                 |
| toString()         | Gives meaningful exception message |
| Hierarchy          | Throwable → Exception → Runtime    |
| Stack Trace        | Call sequence snapshot             |
| Unchecked          | Compiler ignores                   |
| Checked            | Compiler forces handling           |
| throw              | Manually throw exception           |
| throws             | Declare exception                  |
| finally            | Always executes                    |
| try-with-resources | Auto-close resources               |
| Custom Exception   | Domain-specific errors             |