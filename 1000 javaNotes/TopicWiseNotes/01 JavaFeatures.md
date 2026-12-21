Java was developed by "James Gosling"
# JVM Stack Diagram
![[JavaFeatures]]
ROPSPIDAS
### ROBUST :

Robust because , its is designed  ***handle errors safely , avoid crashes ,  protect memory management*** even when programmers makes mistake.

 provides :

1. Strong Memory Management ( no pointers , automatic garbage collection)
2. Exception Handlingy
3. Type checking
4. Byte Code verification
5. Security Features

### PORTABLE :

This **Byte code** can Be run on any machine irrespective of OS, hence portable and platform independent ( no specified architecture)(Architectural Neutral). 

### SIMPLE :

1. No pointers
2. Automatic Memory Management
3. No complex features from c/c++ ( header files , Multiple Inheritance , pre-processors (#include))

### DISTRIBUTED SYSTEMS :

  Multiple computer connected via a network together as a system  

### SECURITY :
1. no pointers ( so Stack corruption , buffer overflow)
2. byte code verification
3. class loader
      bootstrap
      extension
      application
     the classes are loaded in layer wise hence , can't be modified/replaced therefore the core java.lang like packages remain intact
4.  Security Manger
5. Strong exception handling 
6. Sandbox Execution
