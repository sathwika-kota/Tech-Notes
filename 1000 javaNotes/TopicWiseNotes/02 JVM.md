Date: 2026-01-16

Notes:

[[JVM]]
![[JVM]]
# class Loader : 

loading .class Byte code into jvm memory and converting into a class object.
### A) Bootstrap class Loader :

jvm loads core java classes ( java.lang , java.util , java.io.*) , which are present in $JAVA_HOME/lib which are written in c/c++ .    

### B) Extension class Loader : 

This is loaded by Bootstrap class loader , it loads extension/platform classes like javax.* , xml , SQL, securityAPI, there path is  $JAVA_HOME/lib/ext (java 8+) & jmod (java 9). And these are written in java. Also called Platform class Loader.

### C) Application class Loader :

Also called System class Loader.
Loaded by Extension class loader , loads  all the user classes like class Path , IDE projects , JARS u include. These all are written in java.  

#### DELEGATION MODEL :

java follows parent delegation model  i.e before loading a class a class loader asks its parent first . For security and prevent overriding core classes.

## Loading

    ClassLoader reads .class file Creates Class<?> object in Method Area .

### a) Verification
Bytecode checked for:

1. Stack overflow
2. Illegal memory access
3. Security issues

### b) Preparation
        
 Static variables allocated memory .
 Default values assigned .
```java
 static int x; // x = 0
```

### c) Resolution
Symbolic references → Direct references .

## Initialization
         
Static blocks executed .
Static variables assigned actual values .
    
```java
          static int x = 10;
          static {
            System.out.println("Initialized");
          } 
```       
# Method Area : 

   Shared Memory Area , created by JVM ( one per JVM )

| Stored Item      | Explanation                            |
| ---------------- | -------------------------------------- |
| Class metadata   | Class name, package, access modifiers  |
| Method metadata  | Method names, return types, parameters |
| Field metadata   | Instance + static variable info        |
| Bytecode         | Compiled method instructions           |
| Static variables | static int x                           |
| Static blocks    | Code of static {}                      |
| Constant Pool    | Literals & symbolic references         |

##### From java 8 :

   1. Method Area implemented as Metaspace.
  2. Stored in native memory.
  3. No OutOfMemoryError: PermGen.
  4.Now: OutOfMemoryError: Metaspace.

# Heap Area :

1. Runtime area for objects.
2. Shared across all threads.
3. Largest memory area.

| Stored Item        | Explanation                   |
| ------------------ | ----------------------------- |
| Objects            | Created using new             |
| Instance variables | Variables inside objects      |
| Arrays             | Object type                   |
| String objects     | Except string literals (pool) |
##### Garbage Collector works here :
1. Removes unused objects
2. Heap is divided into:
3. Young Generation
4. Old Generation

# Stack Area : 

1. Thread-specific
2.  Each thread has its own stack
3. Created when thread starts

| Stored Item       | Explanation         |
| ----------------- | ------------------- |
| Stack frames      | One per method call |
| Local variables   | Method variables    |
| Primitive values  | int, float, etc     |
| Object references | Points to heap      |
| Return addresses  | Where to go back    |
```java
void test() {
    int a = 10;
    Test t = new Test();
}
```
##### Stack frame contains:   
a = 10
reference t

##### Heap contains:
Object created by new Test()


 ***click below for info***
[[JVMStackArea]]

#  Executive Engine : 

The Execution Engine is the JVM component that executes byte code loaded into memory.

##  Interpreter :

1.  Reads byte code instruction by instruction
2. Executes immediately

## JIT compiler :

### What it does :
1. Detects frequently used code (hotspots).
  2.Compiles byte code → native machine code
  3.Stores compiled code in cache.
### JIT exists:
Interpreter is slow for repeated execution.

# PC REGISTER :

##### Java supports multi-threading:

    Multiple threads run concurrently.
    CPU switches between threads.
    Each thread must remember where it stopped.
    Each thread has its own PC Register.
  
For Java methods → address of the next byte code instruction.
For native methods → PC Register value is undefined.

 1.It is part of JVM runtime memory.
 2.Very small and fast.
 3.Thread-specific.

# Garbage Collector :
Automatically frees unused heap memory.

- Garbage Collector (GC) is an **automatic memory management system** in Java.
- It runs in the **background** to manage heap memory.
- GC identifies **objects that are no longer reachable** by the program.
- Objects with **no active references** are considered garbage.
- **Unused objects are removed** from heap memory to free space.
- **Freed memory is reused** for new object creation.
- Java uses **generational garbage collection**.
- **New objects are collected more frequently** than older objects.
- This improves performance and memory efficiency.
- Garbage collection can be requested using **System.gc()** or **Runtime.getRuntime().gc()**.
- These **methods do not guarantee** garbage collection.
- The **JVM has final control** over when GC runs.

Garbage collection in Java is automatic, generational, and fully controlled by the JVM.

# JNI ( Java native method Interface ) :

JNI is a bridge that allows Java code to call non-Java (native) code written in C / C++.

### Java Native method Libraries :
Platform-specific libraries containing native code used by JVM via JNI.
#### Examples:
| OS      | Library Type |
| ------- | ------------ |
| linux   | .so          |
| windows | .dll         |
| macOs   | .dylib       |
