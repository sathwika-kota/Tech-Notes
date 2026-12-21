### Array Properties in Java

- All arrays in Java are **dynamically allocated** (created at runtime).
- Arrays are **objects** in Java.
- Array length is accessed using the **`length` property**, not a method.
- Array elements are **stored in order** and accessed using **zero-based indexing**.
- A Java array is declared using `[]` after the data type.
- Arrays can be used as:
    - **Static fields**
    - **Local variables**
    - **Method parameters**
- Arrays can store:
    - **Primitive values** (`int`, `char`, etc.)
    - **Object references** (non-primitive types)
- For primitive arrays:
    - Values **may be stored contiguously** (not guaranteed by JVM).
- For object arrays:
    - Array stores **references**
    - Actual objects are stored separately in the **heap**.

### Declaring Array :

```java
type varName[];
type[] varName;
```
### Initializing Array :

```java
intArray = new int[20];

type[] var-name //declaring
type[] var-name = new type [size]; //declaring + allocating
//JVM automatically initializes elements with default values
```

#### Default Initialization (Important) :
When an array is created using `new`:

| Data Type                       | Default value |
| ------------------------------- | ------------- |
| Numeric (`int`, `double`, etc.) | 0             |
| boolean                         | false         |
| Reference types                 | null          |

#### Array Literal in Java :
##### When to use 

- When **size and values are already known**.
- Values are **fixed at creation time**.
- Array length is **determined by number of elements**.

```java
int[] intArray = new int[] {1,2,3,4,5,6,7,8,9,10};
int[] intArray = {1,2,3,4,5,6,7,8,9,10};

```
######Array literal = fixed values at the time of creation

#### Accessing Array Elements:

```java
for (int i = 0; i < intArray.length; i++) {
    System.out.println("Element at index " + i + " : " + intArray[i]);
}

```

### One Mental Model (Remember This Forever) :

- Java never prints objects.  
- It only prints STRINGS.
```java
// So when you do :
System.out.println(obj);
// Java secretly does:
System.out.println(obj.toString());

```

#### What happens WITHOUT overriding `toString()` :

```java
Student s = new Student("Aman");
System.out.println(s);

// output :
Student@3f99bd52

```

#### Why?

- `Student` did not define `toString()` .
-  Java uses **Object class’s `toString()`** .
- That prints:  
    **ClassName + memory hash**
    
❌ Useless for humans  .
✔ Useful for JVM debugging .

#### What happens WHEN you override `toString()` :
```java
class Student {
    String name;

    @Override
    public String toString() {
        return name;
    }
}

// output :
Aman

```

✔ Object → meaningful text  
✔ Clean printing  
✔ Best practice

#### Arrays of Objects + `toString()` :

```java
for (Student s : myStudents) {
    System.out.println(s);
}

// output :
Dharma
Sanvi
Rupa
Ajay

```

What happens?

- Loop prints **each object**
- Each print → calls `toString()`
- Output becomes: the above shown

#### When `toString()` is NOT needed :

```java
System.out.println(
  arr[i].roll_no + " " + arr[i].name
);

```

#### Why no `toString()` here?

- You are **not printing the object**
- You are printing **fields**
- Java already knows how to print `int` and `String`

     **Fields are variables that belong to a class or object.**  
     They store the **data/state** of an object.
     ```java 
     class Student {
    int roll_no;     // field
    String name;     // field
}

     ```

✔ Full control  
✔ No extra method needed

### Golden Rule (Burn This Into Memory) :

**If Java sees an OBJECT → it calls `toString()`**  
**If Java sees PRIMITIVES / STRINGS → prints directly**

#### Using toString():

```java
// Demonstrates printing objects using toString()

class Student {
    String name;

    Student(String name) {
        this.name = name;
    }

    // Defines how a Student object should be printed
    @Override
    public String toString() {
        return name;
    }
}

public class Main {
    public static void main(String[] args) {

        // Array of Student objects
        Student[] myStudents = new Student[] {
            new Student("Dharma"),
            new Student("Sanvi"),
            new Student("Rupa"),
            new Student("Ajay")
        };

        // Printing objects directly
        for (Student s : myStudents) {
            System.out.println(s);   // calls toString()
        }
    }
}

```

#### Without toString() :

```java
// Demonstrates printing object fields manually

class Student {
    int roll_no;
    String name;

    Student(int roll_no, String name) {
        this.roll_no = roll_no;
        this.name = name;
    }
}

public class Main {
    public static void main(String[] args) {

        // Array of Student objects
        Student[] arr = new Student[5];

        arr[0] = new Student(1, "Aman");
        arr[1] = new Student(2, "Vaibhav");
        arr[2] = new Student(3, "Shikar");
        arr[3] = new Student(4, "Dharmesh");
        arr[4] = new Student(5, "Mohit");

        // Printing fields manually
        for (int i = 0; i < arr.length; i++) {
            System.out.println(
                "Element at " + i + " : { " +
                arr[i].roll_no + " " +
                arr[i].name + " }"
            );
        }
    }
}

```

When  you try Accessing an element outside the Array Size you get ArrayIndexOutOfBoundsException thrown by jvm.

[[ArrayTypes]]
[[ObjectClone]]
[[ArrayMethods]]
[[jaggedArrays]]
