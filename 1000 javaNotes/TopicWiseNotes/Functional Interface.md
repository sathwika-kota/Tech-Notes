- Exactly 1 Abstract Method
- Any No. of Default & Static Methods
- We can invoke lambda Expression using Functional Expression.

```java
@FunctionalInterrface
public interface MyInterface(){

public void SayHello();

default void saybye(){};

public static void sayOk(){};

}
```

#### What is the Advantage of this Annotation
- It restrict the interface to b functional Interface
i.e if people have already used one lambda Expression and some new  team member added another abstract method in interface all the lambda expressions will ahve errors.

#### Inheritance in Functional Interface :

Parent.java
```java
Package Main;
public interface Parent {
public void SayHello();
}
```
child.java
```java
Package main;
@FunctionalInterface
public interface Child extends Parent {
// this is functional Interface
}
```

No more than 1 Abstract method :
```java
Package main;
@FunctionalInterface
public interface Child extends Parent {
// this(child) is not functional Interface gives out error
public void SayBye();
}
```

Can be any no. of default & Static methods :
```java
Package main;
@FunctionalInterface
public interface Child extends Parent {
// this(child) is functional Interface
public void SayHello();// redefined
default void sayBye(){};
}
```

