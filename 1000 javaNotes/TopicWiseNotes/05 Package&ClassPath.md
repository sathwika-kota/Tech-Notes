Date : 2026/01/16

Notes :

# Package :

- Packages are like folders for organizing Java classes, similar to how you organize files on your computer.
- They help differentiate between classes with the same name.

![[Package.png]]
Animal.java
```java
package Test;

public class Animal {

    public void makeSound() {
        System.out.println("Some Sound");
    }

}

```

Test.java
```java
package Test;

public class Cat extends Animal {

    public void makeSound() {
        System.out.println("Meow!!");
    }

}
```

Dog.java
```java
package Test;

public class Dog extends Animal {

    public void makeSound() {
        System.out.println("Bow!!");
    }

}

```

Test.java
```java
package Test;

public class Test {

    public static void main(String[] args) {
        System.out.println(" Hello World ");
    }

}
```

##### Here , we use the same Package Name for all the classes in that package.

![[PackageNameSame.png]]
***U get an error like this cuz , of same class name conflict in the same package***
![[PackageConflict.png]]
![[AnotherPackage.png]]
```java
package Test2;

public class Test {

    public static void main(String[] args) {
        System.out.println(" Hello World ");
    }

}

```

```java
package Test;

public class Test {

    public static void main(String[] args) {

        System.out.println(" Hello World ");

        String str = " Vipul ";
        System.out.println(Math.PI);

        Cat cat = new Cat();

        test2.Cat cat2 = new test2.Cat();
    }

}

```

- String & Math builtin classes . So they're not explicitly used
i.e they're directly used. (java.lang).
- Here , For Cat create object with packageName.ClassName.

javac Test

java Test  => Gives error because , we need to take it according to package-wise.

java test/Test

The standard naming convention for root packages is reversed domain name, followed by the project name, and then specific sub-packages .
  For example, **com.engineeringdigest.corejava.animals** .All package names should be in lowercase .
  
  ![[Accessingclass.png]]
  