- Static Methods in interface are those Methods , which are defined in the Interface with the Keyword Static.
- contains the complete definition of the function.
-  can't be overridden or changed in the implementation class.

```java
pacakge com.edigist.StaticMethods;

interface A{
static void SayHello(){
System.out.println("hello ! ");
}
}

public class  MyClass implements A{
public static void main(String[] args){
Myclass obj = new Myclass();
obj.SayHello();
Myclass.SayHello(); // these gives out the error cuz static methods aren't called like this 
}}
```

```java
// pacakge com.edigist.StaticMethods;

interface A{
static void SayHello(){
System.out.println("hello ! ");
}
}

public class  MyClass implements A{
public static void main(String[] args){
MyClass obj = new MyClass();
A.SayHello(); 
}}
```

```java
// pacakge com.edigist.StaticMethods;

interface A{
static void SayHello(){
System.out.println("hello ! ");
}
}

public class  MyClass implements A{
void sayHello(){ // private static void Hello(){}
 System.out.println("Hello there !!");
 }
}
// this doesn't give the error cuz the methods are different and we are not overiding
```

### New Learning's

```java
public class Myclass {
public static void main (String[] args){
System.out.println("hello from class ");
}
}
```
 This happend  after  java1.8
```java
public interface MyInterface{
public static void main(String[] args){
System.out.println("Hello from Interface");
}
}
```

