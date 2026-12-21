- A Boolean Valued Function
- Predicate is a Functional Interface.
- Holds a condition

- Functional Inteface act as type for lambda Expression


```java
import java.util.function.Predicate;

public class Main {
    public static void main(String[] args) {

        Predicate<Integer> predicate = x -> x > 100000;

        System.out.println(predicate.test(10000000)); // true

        int salary = 90;
        if (predicate.test(salary)) {
            System.out.println("true");
        }
    }
}

```

```java
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {

        List<Integer> numbers = Arrays.asList(1,2,3,4,5,6,7,8,9,10);

        int sum = numbers.stream()
                         .filter(n -> n % 2 == 0)   // keep even numbers
                         .mapToInt(n -> n)          // convert Integer to int
                         .sum();                    // sum them

        System.out.println("Sum of even numbers: " + sum);
    }
}

```

```java
import java.util.Arrays;
import java.util.List;
import java.util.function.Predicate;

public class Main {
    public static void main(String[] args) {

        Predicate<Integer> isEven = x -> x % 2 == 0;

        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

        for (Integer i : numbers) {
            if (isEven.test(i)) {
                System.out.println(i);
            }
        }
    }
}

```

```java
import java.util.function.Predicate;

public class Main {
    public static void main(String[] args) {

        Predicate<Integer> isEven = x -> x % 2 == 0;

        Predicate<String> startsWithLetterV =
                x -> x.toLowerCase().charAt(0) == 'v';

        System.out.println(startsWithLetterV.test("Vipul")); // true
        System.out.println(startsWithLetterV.test("Rahul")); // false
    }
}

```

#### Default & Static methods inside 'predicate' interface

```java
import java.util.function.Predicate;

public class main{
     public static void main(String[] args){
          Predicate<String> startsWithLetterV = x->x.toLowerCase().charAt(0)== 'v';
          Predicate<String> endsWithLetterL = x->x.toLowerCase().charAt(x.length()-1)== 'l';
          Predicate<String> and = startsWithLetterV.and(endsWithLetterL);
          System.out.println(and.test("Vipul"));
     }
}
```

```java
import java.util.function.Predicate;

public class main{
     public static void main(String[] args){
          Predicate<String> startsWithLetterV = x->x.toLowerCase().charAt(0)== 'v';
          Predicate<String> endsWithLetterL = x->x.toLowerCase().charAt(x.length()-1)== 'l';
          Predicate<String> or = startsWithLetterV.or(endsWithLetterL);
          System.out.println(or.test("Vipul"));
     }
}
```

```java
import java.util.function.Predicate;

public class main{
     public static void main(String[] args){
          Predicate<String> startsWithLetterV = x->x.toLowerCase().charAt(0)== 'v';
          Predicate<String> endsWithLetterL = x->x.toLowerCase().charAt(x.length()-1)== 'l';
          
          System.out.println( startsWithLetterV.negate().test("Vipul"));
     }
}
```

```java
import java.util.function.Predicate;

public class Main {
    public static void main(String[] args) {

        Predicate<String> startsWithLetterV =
                x -> x.toLowerCase().charAt(0) == 'v';

        Predicate<String> endsWithLetterL =
                x -> x.toLowerCase().charAt(x.length() - 1) == 'l';

        Predicate<Object> predicate = Predicate.isEqual("vipul");

        System.out.println(predicate.test("gyuhj")); // false
        System.out.println(predicate.test("vipul")); // true
    }
}

```
##### Customized
```java
import java.util.function.Predicate;

public class Main {

    public static void main(String[] args) {

        // Predicate for String
        Predicate<String> startsWithLetterV =
                x -> x.toLowerCase().charAt(0) == 'v';

        Predicate<String> endsWithLetterL =
                x -> x.toLowerCase().charAt(x.length() - 1) == 'l';

        // Student objects
        Student s1 = new Student("Vipul", 1);
        Student s2 = new Student("Ram", 2);

        // Predicate for Student
        Predicate<Student> studentPredicate =
                x -> x.getId() > 1;

        System.out.println(studentPredicate.test(s2)); // true
    }

    private static class Student {
        private String name;
        private int id;

        public Student(String name, int id) {
            this.name = name;
            this.id = id;
        }

        public int getId() {
            return id;
        }

        public String getName() {
            return name;
        }
    }
}

```
