A Stream in Java 8 is a sequence of elements from a collection that lets you process data functionally (filter, map, sort, reduce) without modifying the original data.

```java
import java.util.Arrays;

public class Test {

    public static void main(String[] args) {

        // imperative approach
        int[] array = {1, 2, 3, 4, 5};
        int sum = 0;

        for (int i = 0; i < array.length; i++) {
            if (array[i] % 2 == 0) {
                sum += array[i];
            }
        }

        System.out.println("Imperative sum = " + sum);

        // stream approach
        int[] array2 = {1, 2, 3, 4, 5};
        int sum2 = Arrays.stream(array2)
                         .filter(n -> n % 2 == 0)
                         .sum();

        System.out.println("Stream sum = " + sum2);
    }
}
```


**Readability** : Streams provide a more readable and expressive way to perform operations on collections. The syntax is concise and easy to understand, making it easier for other developers to read and maintain your code.

**Flexibility** : Streams allow you to perform a variety of operations on collections, such as filtering, mapping, and reducing, without having to write multiple loops or methods. This can save time and make your code more flexible.

**Parallelism** : Streams can be processed in parallel, which can provide a significant performance boost for large collections. With a for loop, you would have to write your own multi-threaded code to achieve parallelism.

**Encapsulation** : Streams encourage encapsulation, as you can perform a series of operations on a collection without modifying the original data. This can help prevent bugs and improve code reliability.

##### Representing in Stream format
```java
import java.util.Arrays;
public class Test{
     public static void main(String[] args){
     // imperative approach
     int[] array = {1,2,3,4,5};
     int sum =0 ;
     for( int i =0 ; i< array.length ; i++){
          if(array[i] % 2 ==0){
               sum += array[i];
          }
     }
     //Stream
     int[] array2 ={ 1,2,3,4,5};
     int sum2 = Arrays.stream(array2).filter(n -> n%2 ==0).sum();
     System.out.println(sum2);
     }
}
```
##### Stream in String Form

```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Stream;

public class Test{
     public static void main(String[] args){
       List<String> list = Arrays.asList("apple" , "Banana", "Cherry");
       Stream<String> myStream = list.stream();
       
       String[] array ={"apple", "banana", "cherry"};
       Stream<String> stream = Arrays.stream(array);
       stream.forEach(System.out::println);
     }
}
```

#### What happens when you do this 
```java
System.out.println(stream);

//It Prints out like this
java.util.stream.ReferencePipeline$Head@3d075dc0
```
Why?
Because Stream is not a data structure. It’s a pipeline. Printing it just prints its object reference, not the elements.

#### Different Ways of using Stream
```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Stream;
import java.util.Random;

public class Test {
    public static void main(String[] args) {

        // 1. Stream from List
        List<String> list = Arrays.asList("apple", "Banana", "Cherry");
        Stream<String> myStream = list.stream();
        myStream.forEach(System.out::println);

        // 2. Stream from Array
        String[] array = {"apple", "Banana", "cherry"};
        Stream<String> stream = Arrays.stream(array);
        stream.forEach(System.out::println);

        // 3. Stream using Stream.of()
        Stream<Integer> integerStream = Stream.of(1, 2, 3);
        integerStream.forEach(System.out::println);

        // 4. Infinite stream using iterate()
        Stream<Integer> limit = Stream.iterate(0, n -> n + 1).limit(10);
        limit.forEach(System.out::println);

        // 5. Infinite stream using generate()
        Stream<Double> limit1 = Stream.generate(Math::random).limit(5);
        limit1.forEach(System.out::println);
        
        // 
        Stream<Double> limit11 = Stream.generate(() -> Math.random() * 100).limit(5);
limit11.forEach(System.out::println);

    }
}
```

### Stream Operations

#### Collectors
```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class Test {
    public static void main(String[] args) {

        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 345, 46, 78, 678);
// Filter

        List<Integer> filteredList = list.stream()
                                         .filter(x -> x % 2 == 0)
                                         .collect(Collectors.toList());

        System.out.println(filteredList);
// map
       List<Integer> mappedList = filteredList.stream().map(x -> x/2).collect(Collectors.toList());
       System.out.println(mappedList);
       
           }
}
```

```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class Test {
    public static void main(String[] args) {

        List<Integer> list = Arrays.asList(1, 2, 3,4,3,5, 4, 5, 6, 7, 345, 46, 78, 678);
        
        List<Integer> filteredList = list.stream()
                                         .filter(x -> x % 2 == 0)
                                         .map(x -> x/2)
                                         .distinct()
                                         .sorted()
                                         .collect(Collectors.toList());  
        System.out.println(filteredList);                                 
        
        
     }   
}        
```

default sorted() is ascending order else u want in descending order than use 
**sorted( ( a , b )-> ( b - a ) )**

```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Stream;
import java.util.stream.Collectors;

public class Test {
    public static void main(String[] args) {

        List<Integer> list = Arrays.asList(1, 2, 3,4,3,5, 4, 5, 6, 7, 345, 46, 78, 678);
        
        List<Integer> filteredList = list.stream()
                                         .filter(x -> x % 2 == 0)
                                         .map(x -> x/2)
                                         .distinct()
                                         .sorted()
                                         .limit(10)
                                         .skip(1)
                                         .collect(Collectors.toList());  
        System.out.println(filteredList);                                 
        
        
        List<Integer> collect = Stream.iterate(0, x -> x+1)
                                         .limit(101)
                                         .skip(1)
                                         .filter(x -> x % 2 == 0)
                                         .map(x -> x/10)
                                         .distinct()
                                         .collect(Collectors.toList());  
        System.out.println(collect);                                 
        
        
     }   
}        
```

**Peek** : Returns same element .
For observation	.
Debugging .

```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Stream;
import java.util.stream.Collectors;

public class Test {
    public static void main(String[] args) {

        List<Integer> collect = Stream.iterate(0, x -> x+1)
                                         .limit(101)
                                         .skip(1)
                                         .filter(x -> x % 2 == 0)
                                         .map(x -> x/10)
                                         .distinct()
                                         .sorted()
                                         .peek(x -> System.out.println("peek : "+x))
                                         .collect(Collectors.toList());  
        System.out.println(collect);                                 
        
        
     }   
}        
```

##### Terminal Operator's
**max()**
this gives error cuz max is a terminal operator
```java
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.Stream;

public class Test{
      public static void main(String[] args){
          Stream.iterate(0,x-> x+1).limit(101).map(x -> x/20).distinct().max((a , b) -> a - b).collect(Collectors.toList());
          System.out.println(collect);
      }
}
```

`Optional<T>` = **a box that may or may not contain a value**
- ✔ value present
- ❌ value absent (empty)

```java
import java.util.stream.Stream;

public class Test {
    public static void main(String[] args) {

        int maxValue = Stream.iterate(0, x -> x + 1) // can use Integer also
                .limit(101)
                .map(x -> x / 20)
                .distinct()
                .max((a, b) -> a - b)  // using your comparator
                .get();               // extract value

        System.out.println(maxValue);
    }
}

```

used optional
```java
import java.util.Optional;
import java.util.stream.Stream;

public class Test {
    public static void main(String[] args) {

        Optional<Integer> maxValue =
                Stream.iterate(0, x -> x + 1)
                      .limit(101)
                      .map(x -> x / 20)
                      .distinct()
                      .max(Integer::compareTo);

        System.out.println(maxValue);
    }
}
```

```java
import java.util.stream.Stream;

public class Test {
    public static void main(String[] args) {

        Integer maxValue = Stream.iterate(0, x -> x + 1) // can use Integer also
                .limit(101)
                .map(x -> x / 20)
                .distinct()
                .peek(System.out::println)
                .max((a, b) -> a - b)  // using your comparator
                .get();               // extract value

        System.out.println(maxValue);
    }
}

```

#### count
when used integer u get long cannot be converted to integer ,
because count() returns long, not int.
```java
import java.util.stream.Stream;

public class Test {
    public static void main(String[] args) {

        long CountValue = Stream.iterate(0, x -> x + 1) // can use Integer also
                .limit(101)
                .map(x -> x / 20)
                .distinct()
                .count();               // extract value

        System.out.println(CountValue);
    }
}

```

#### ParallelStream

Splits data into chunks
Processes chunks concurrently
Uses ForkJoinPool (common pool)

parallelStream() improves performance for CPU-intensive tasks on large datasets, but order is not guaranteed and it should not be used with shared mutable state.

```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Stream;

public class Test{
      public static void main(String[] args){
          List<Integer> list = Arrays.asList(1,2,3,4);
          list.parallelStream()
          .forEach(n -> System.out.println(n + " : " +Thread.currentThread()
          .getName())
               );
      }
}
```
