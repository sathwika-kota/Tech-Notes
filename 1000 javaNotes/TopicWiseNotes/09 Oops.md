### What is OOPS?

**Object-Oriented Programming System** organizes code using **objects & classes**.
#### Core OOPS Concepts (ALL)
| Concept       | Meaning                                 |
| ------------- | --------------------------------------- |
| Class         | Blueprint of an object                  |
| Object        | Real-world instance                     |
| Encapsulation | Data hiding using access modifiers      |
| Abstraction   | Showing essential features only         |
| Inheritance   | Acquiring properties from parent class  |
| Polymorphism  | One interface, multiple implementations |
#### Why Java is NOT Pure OOP

Java violates **2 conditions** of pure OOP:
1. **Primitive data types are not objects**
2. **Static members** belong to class, not object
➡ Wrapper classes + autoboxing exist, but still Java is **not purely OOP**

### What is a Class?

> A **user-defined blueprint** representing common properties & behaviors.
####  Key Points

- Does **NOT occupy memory**
- Can create **multiple objects**
- Contains:
    - Data members (variables)
    - Methods
    - Constructors
    - Nested classes
    - Interfaces

### What is an Object?

 A **real-world entity** created from a class.
#### Key Points

- Allocated in **Heap memory**
- Accessed using **reference variable**
- Non-primitive data types always stored in heap

```java
class Car {
    String brand;     // property
    int speed;        // property

    void accelerate() {   // behavior
        speed += 10;
        System.out.println(speed);
    }
}

public class Main {
    public static void main(String[] args) {
        Car c = new Car();   // object creation
        c.brand = "BMW";
        c.accelerate();
    }
}
```

### Properties & Behavior (Example: Car)

**Properties (State)**
- Model no, Brand, Color, Speed
**Behavior (Methods)**
- Accelerate, Brake

### Ways to Create an Object
| Way               | Description                     |
| ----------------- | ------------------------------- |
| `new` keyword     | Most common                     |
| `Class.forName()` | Loads class dynamically         |
| `newInstance()`   | Creates object using reflection |
| `clone()`         | Creates copy of object          |
| Deserialization   | Creates object from file        |

```java
Test t = new Test();
```
#### Using `Class.forName()`

```java
Class c = Class.forName("Test");
Object o = c.newInstance();
```

#### Using `clone()`

```java
class A implements Cloneable {
    protected Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}
```

#### Using Deserialization
```java
ObjectInputStream in = new ObjectInputStream(new FileInputStream("data"));
Object obj = in.readObject();
```

#### Anonymous Objects
 Objects created **without reference variable**
### Used for:

- Immediate method call
- Event handling (AWT, Swing)

```java
new Thread(() -> System.out.println("Hello")).start();
```

#### Method Declaration
```java
access_modifier return_type method_name(parameter_list)
throws ExceptionList {
    method body;
}
```

| Part            | Meaning                             |
| --------------- | ----------------------------------- |
| Access Modifier | public, private, protected, default |
| Return Type     | Value returned                      |
| Method Name     | Verb, camelCase                     |
| Parameters      | Input values                        |
| Exception List  | Exceptions method may throw         |
| Body            | Logic                               |
```java
public int add(int a, int b) throws IllegalArgumentException {
    return a + b;
}
```

#### Access Modifiers
| Modifier  | Scope                   |
| --------- | ----------------------- |
| public    | Everywhere              |
| protected | Same package + subclass |
| default   | Same package            |
| private   | Same class              |
```java
class Demo {
    public int a = 10;
    protected int b = 20;
    int c = 30;           // default
    private int d = 40;
}
```

#### Naming Rules
- **Class** → Noun, PascalCase (`Student`)
- **Method** → Verb, camelCase (`getData`)
- **Variables** → camelCase
- **Constants** → UPPER_CASE

#### Types of Methods

### Instance Method

- Called using **object**
- Access instance data
```java
obj.method();
```

### Static Method

- Called using **class name**
- Cannot access instance data directly
```java
ClassName.method();
```

```java
class Test {
    int x = 10;

    void instanceMethod() {
        System.out.println(x);
    }

    static void staticMethod() {
        System.out.println("Static call");
    }
}

public class Main {
    public static void main(String[] args) {
        Test t = new Test();
        t.instanceMethod();     // object needed
        Test.staticMethod();    // class name
    }
}
```

### Method Signature

- **Method name + parameter list**
- ❌ Return type is NOT part of signature
```java
void show(int a)
void show(int a, int b)
```
✔ Signature = **method name + parameters**  
❌ Return type NOT included

### Message Passing

 Objects communicate by calling **methods of other objects**
####  Example Flow
- Messenger → sends message
- Person → receives & executes method
➡ Enables **object interaction**
```java
class Person {
    void greet(String msg) {
        System.out.println("Person says: " + msg);
    }
}

class Messenger {
    void send(Person p, String msg) {
        p.greet(msg);   // message passing
    }
}

public class Main {
    public static void main(String[] args) {
        Person p = new Person();
        Messenger m = new Messenger();
        m.send(p, "Hello!");
    }
}
```

### Method Calling & Stack Memory

- Every method call creates **stack frame**
- Stack frame contains:
    - Parameters
    - Local variables
    - Return address
 - Frame is destroyed after execution

### Constructor Rules

- Same name as class
- No return type
- Called automatically during object creation
- Every class has **at least one constructor**
- If none written → compiler provides **default constructor**

```java
class Animal {
    Animal() {
        System.out.println("Animal constructor");
    }
}

class Dog extends Animal {
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
    }
}
```
✔ Default constructor provided  
✔ `super()` called implicitly
### Inheritance & Constructors

- Child constructor **implicitly calls `super()`**
- Parent constructor executes first
```java
class A {
    void show() {
        System.out.println("Class A");
    }
}

class B extends A {
}

public class Main {
    public static void main(String[] args) {
        B obj = new B();
        obj.show();
    }
}
```
Child acquires parent behavior.
### Inner Classes

 Class defined inside another class
####  Rules
- Can access **private members** of outer class
- Cannot exist independently
- Needs outer class instance

### Polymorphism

#### Compile-time
- Method overloading
```java
class Calc {
    int add(int a, int b) { return a + b; }
    int add(int a, int b, int c) { return a + b + c; }
}
```
#### Runtime
- Method overriding
```java
class Parent {
    void show() { System.out.println("Parent"); }
}

class Child extends Parent {
    void show() { System.out.println("Child"); }
}
```
### Abstraction

- Achieved using:
     -  Abstract classes
    - Interfaces
- Hides implementation details
```java
abstract class Shape {
    abstract void draw();
}

class Circle extends Shape {
    void draw() {
        System.out.println("Drawing Circle");
    }
}
```
✔ Implementation hidden  
✔ Only behavior exposed

### Encapsulation
```java
class Student {
    private int age;

    public void setAge(int a) {
        age = a;
    }

    public int getAge() {
        return age;
    }
}
```

### Advantages of Methods

- Code reusability    
- Readability
- Modularity
- Maintainability
- Optimization

[[Abstraction]]
[[Encapsulation]]
[[Inheritence]]
[[Polymorphism]]
[[AccessModifiers]]
[[Constructors]]
[[This]]
[[Interfaces]]
[[Instances]]
[[Static]]
[[innerClasses]]