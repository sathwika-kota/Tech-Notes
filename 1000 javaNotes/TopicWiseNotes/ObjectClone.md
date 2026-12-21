### What is Cloning?
Cloning means creating a new object with the same data as an existing object, but at a different memory location.
###### example :
Original Student ID card → **duplicate card**, not the same card.

#### Why Do We Need Cloning?
We clone objects to:

- ✅ Preserve the original object.
- ✅ Work with a copy safely.
- ✅ Modify data without side effects.
- ✅ Avoid rewriting object creation logic.

#### How Cloning Works in Java (Core Rule)

```java
Object clone() throws CloneNotSupportedException

```

- Defined in `java.lang.Object`
- It is **protected**
- Returns an **Object**
- Performs **field-by-field copy**

#### Cloneable Interface

```java
class Student implements Cloneable { }

```

- Marker interface (no methods)
- Tells JVM: **“This object is allowed to be cloned”**
- ❌ Without it → `CloneNotSupportedException`

### Proper Steps to Clone an Object

Step 1: Implement `Cloneable`
Step 2: Override `clone()` and make it `public`
Step 3: Call `super.clone()`
Step 4: Handle `CloneNotSupportedException`

```java
@Override
public Object clone() throws CloneNotSupportedException {
    return super.clone();
}

```

Why `super.clone()`?

- Actual cloning logic exists in `Object.clone()`
- Calling `clone()` directly causes **infinite recursion**

#### Reference vs Content Check
```java
s1 == s2          // false (different memory)
s1.equals(s2)     // true (same data)

```

 `==` → memory reference  
 `equals()` → content comparison (if overridden)

## Shallow Cloning 
Copies the top-level object only.
### Behavior:

- Primitives → copied
- Immutable objects (String) → safe
- Mutable objects → **shared reference ❌**

```java
Student s2 = (Student) s1.clone();

```
###### ⚠ Risk:
Changing nested object affects both copies.

#### Mutable vs Immutable (Very Important)
| Type      | Example                     | Safe in shallow cone ? |
| --------- | --------------------------- | ---------------------- |
| Immutable | String , Integer            | yes                    |
| Mutable   | ArrayLIist , Custom Objects | No                     |
## Deep Cloning
Creates a new object AND new copies of all nested objects
### How?
- First do shallow clone
- Then manually clone mutable fields
```java
Student cloned = (Student) super.clone();
cloned.address = (Address) address.clone();

```
No shared references  
✅ Safe modifications

#### What Happens If You Skip Deep Clone?

```java
cloned.address = address;

```

❌ Both objects share same `Address`  
❌ Modifying one affects the other

#### Cloning Arrays
##### 1D Array (Deep Copy for primitives)

```java
int[] copy = arr.clone();

```
- New array
- Values copied

##### 2D Array (Shallow Copy)

```java
int[][] copy = arr.clone();

```

- Outer array new
- Inner arrays shared ❌
 Deep copy needed for nested arrays

##### Cloning Collections
```java
ArrayList<Integer> copy = new ArrayList<>(original);

```

- Structure copied
- Elements still shared (shallow)
 Deep copy needed if elements are mutable

##### Serialization for Cloning (Read Later)

 Alternative deep copy method using serialization/deserialization   (Slower but effective).

### Basic Object Cloning (Cloneable + clone())
```java
class Student implements Cloneable {
    int id;
    String name;

    Student(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone(); // shallow copy
    }
}

public class Main {
    public static void main(String[] args) throws CloneNotSupportedException {
        Student s1 = new Student(101, "Alice");
        Student s2 = (Student) s1.clone();

        System.out.println(s1 == s2);          // false (different memory)
        System.out.println(s1.name.equals(s2.name)); // true (same data)
    }
}

```
✔ New object  
✔ Same values  
✔ Different memory

### Why `super.clone()` is Mandatory

```java
@Override
public Object clone() throws CloneNotSupportedException {
    return super.clone(); // Object class does the real copying
}

```

❌ Calling `clone()` directly → infinite recursion  
✔ `super.clone()` → safe, JVM-level copy

### Shallow Cloning (Problem Case)
```java
class Address {
    String city;
}

class Student implements Cloneable {
    int id;
    Address address;

    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone(); // shallow
    }
}

```
```java
public class Main {
    public static void main(String[] args) throws CloneNotSupportedException {

        Address addr = new Address("Delhi");
        Student s1 = new Student(101, "Alice", addr);

        Student s2 = (Student) s1.clone();

        // Modify cloned object's address
        s2.address.city = "Mumbai";

        System.out.println("s1 city: " + s1.address.city); // Mumbai ❌
        System.out.println("s2 city: " + s2.address.city); // Mumbai
    }
}


```

⚠ Inner object shared  
⚠ Dangerous with mutable objects

###  Deep Cloning (Correct Way)
```java
class Address implements Cloneable {
    String city;

    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}

class Student implements Cloneable {
    int id;
    Address address;

    @Override
    public Object clone() throws CloneNotSupportedException {
        Student cloned = (Student) super.clone(); // shallow
        cloned.address = (Address) address.clone(); // deep
        return cloned;
    }
}

```

```java
public class Main {
    public static void main(String[] args) throws CloneNotSupportedException {

        Address addr = new Address("Delhi");
        Student s1 = new Student(101, "Alice", addr);

        Student s2 = (Student) s1.clone();

        s2.address.city = "Mumbai";

        System.out.println("s1 city: " + s1.address.city); // Delhi ✅
        System.out.println("s2 city: " + s2.address.city); // Mumbai
    }
}


```
✔ No shared references  
✔ Safe modification

### Immutable Objects + Shallow Clone (Safe)
```java
class Student implements Cloneable {
    int id;
    String name; // String is immutable

    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}

```

✔ Strings cannot be modified  
✔ Shallow clone is enough

##### 1D Array (Deep for primitives)

```java
int[] a = {1, 2, 3};
int[] b = a.clone();

```

##### 2D Array (Shallow)

```java
int[][] a = {{1,2},{3,4}};
int[][] b = a.clone(); // inner arrays shared

```

##### Cloning Collections
```java
ArrayList<Integer> list1 = new ArrayList<>();
ArrayList<Integer> list2 = new ArrayList<>(list1);

```

####  ONE FINAL CODE (CLONING + equals + MEMORY)

```java
class Address implements Cloneable {
    String city;

    Address(String city) {
        this.city = city;
    }

    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone(); // safe (String is immutable)
    }
}

class Student implements Cloneable {
    int id;
    String name;
    Address address; // mutable object

    Student(int id, String name, Address address) {
        this.id = id;
        this.name = name;
        this.address = address;
    }

    // Deep cloning
    @Override
    public Object clone() throws CloneNotSupportedException {
        Student cloned = (Student) super.clone();       // shallow copy
        cloned.address = (Address) address.clone();    // deep copy
        return cloned;
    }

    // Logical equality (data comparison)
    @Override
    public boolean equals(Object obj) {

        if (this == obj) return true;   // same reference

        if (obj == null || getClass() != obj.getClass())
            return false;

        Student other = (Student) obj;

        return this.id == other.id &&
               this.name.equals(other.name);
    }
}

public class Main {
    public static void main(String[] args) throws CloneNotSupportedException {

        Address addr = new Address("Delhi");
        Student s1 = new Student(101, "Alice", addr);

        Student s2 = (Student) s1.clone();

        // Modify clone
        s2.address.city = "Mumbai";

        System.out.println("s1 city : " + s1.address.city); // Delhi
        System.out.println("s2 city : " + s2.address.city); // Mumbai

        System.out.println(s1 == s2);        // false (different memory)
        System.out.println(s1.equals(s2));  // true  (same data)
    }
}

```