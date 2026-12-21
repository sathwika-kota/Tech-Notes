Until 1.7  only  public abstract methods were allowed , whether we declare by writing  or not .Similarly Public static final variables were allowed,
Since java8 , We can Have Concerete Methods as well , inside interface.

```java
interface Parent {
default void SayHello(){
System.out.println("Say Hello");
}
}

class child implements  Parent {
}
public class MyClass{
public static void main(String[] args){
child c = new child();
c.SayHello();

}
}
```
(or)
```java
interface Parent {
default void SayHello(){
System.out.println("Say Hello");
}
}

class child implements  Parent {
@Override
public void SayHello(){
System.out.println("Child Says hello");
}
}

public class MyClass{
public static void main(String[] args){
child c = new child();
c.SayHello();

}
}
```
(or ) Making parents Object
```java
interface Parent {
default void SayHello(){
System.out.println("Say Hello");
}
}

class child implements  Parent {
@Override
public void SayHello(){
System.out.println("Child Says Hello");
}
}
public class MyClass{
public static void main(String[] args){
Parent c = new child(); // inspite of making parents Object still the child says hello is printed
c.SayHello();

}
}
```

#### Interview favorite Quest

```java
Pacakge com.edigest.defaultMethods;
interface A{
default void SayHello(){
System.out.println("A Sayhello");
}
}
interface B{
default void SayHello(){
System.out.println("B SayHello");
}
}

public class MyClass implements A,B {
public static vodi main(String[] args){
MyClass myclass = new MyClass();
myclass.SayHello(); // this gives out error cuz it's confused whether it // asking to call interface A or B and they have same parameters. inf the // interface B is written like this  
// default void SayHello(int a ){
//  sop("hi"); then it executes correctly , here signanture is different }
}
}
```


```java
// To avoid the error u either override or make  u r own
//here we are overriding
Pacakge com.edigest.defaultMethods;
interface A{
default void SayHello(){
System.out.println("A Sayhello");
}
}
interface B{
default void SayHello(){
System.out.println("B SayHello");
}
}

public class MyClass implements A,B {
public static vodi main(String[] args){
MyClass myclass = new MyClass();
myclass.SayHello(); 
}
@Override
public void SayHello(){
B.super.SayHello();
}
}
```
(0r)
```java
Pacakge com.edigest.defaultMethods;
interface A{
default void SayHello(){
System.out.println("A Sayhello");
}
}
interface B{
default void SayHello(){
System.out.println("B SayHello");
}
}

public class MyClass implements A,B {
public static vodi main(String[] args){
MyClass myclass = new MyClass();
myclass.SayHello(); 
}
@Override
public void SayHello(){
System.out.Println("This is My own implimentation");
}
}
```
