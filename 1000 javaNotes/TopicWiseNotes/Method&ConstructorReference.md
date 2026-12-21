Method references allow us to refer to a method without invoking it, making our code cleaner and more readable . They can be used in place of a lambda expression only calls an existing method.

#### Method

###### Normally defining Method
```java
import java.util.Arrays;
import java.util.List;

public class Test{
  public static void print(String s){
       System.out.println(s);
  }
  
  public static void main(String[] args){
        List<String> students = Arrays.asList("Alice" , "Bob", "Charlie");
        students.forEach(x->System.out.println(x));
  }
}
```

###### Method reference
```java
import java.util.Arrays;
import java.util.List;

public class Test{
  public static void print(String s){
       System.out.println(s);
  }
  
  public static void main(String[] args){
        List<String> students = Arrays.asList("Alice" , "Bob", "Charlie");
        students.forEach(Test::print);
  }
}
```


###### Normally Method defining

```java
import java.util.Arrays;
import java.util.List;

public class Test {

    public static void Print(String s) {
        System.out.println(s);
    }

    public static void main(String[] args) {
        List<String> students = Arrays.asList("Alice", "Bob", "Charlie");

        students.forEach(x -> hello(x));
    }

    private static void hello(String s) {
        System.out.println(s);
    }
}

```


```java
import java.util.Arrays;
import java.util.List;

public class Test {

    public static void Print(String s) {
        System.out.println(s);
    }

    public static void main(String[] args) {
        List<String> students = Arrays.asList("Alice", "Bob", "Charlie");

        students.forEach(Test::hello);
        System.out.println("this is print Statement");
        students.forEach(Test::Print);
    }

    private static void hello(String s) {
        System.out.println(s);
    }
}

```

#### if the method created isn't Static

```java
import java.util.Arrays;
import java.util.List;

public class Test {

    public void Print(String s) {
        System.out.println(s);
    }

    public static void main(String[] args) {
        List<String> students = Arrays.asList("Alice", "Bob", "Charlie");

        students.forEach(Test::hello);
        System.out.println("this is print Statement");
        Test test = new Test();
        students.forEach(test::Print);//small t
    }

    private static void hello(String s) {
        System.out.println(s);
    }
}
```


#### Constructor
```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

class Student {
    private String name;

    public Student(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}

public class Test {
    public static void main(String[] args) {

        List<String> names = Arrays.asList("Alice", "Bob", "Charlie");

        List<Student> students =
                names.stream()
                     .map(x-> new Student(x))
                     .collect(Collectors.toList());
                     
       students.forEach(s -> System.out.println(s.getName()));           
    }
}

```
###### reference type
```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

class Student {
    private String name;

    public Student(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}

public class Test {
    public static void main(String[] args) {

        List<String> names = Arrays.asList("Alice", "Bob", "Charlie");

        List<Student> students =
                names.stream()
                     .map(Student::new)
                     .collect(Collectors.toList());
                     
       students.forEach(s -> System.out.println(s.getName()));           
    }
}
```
