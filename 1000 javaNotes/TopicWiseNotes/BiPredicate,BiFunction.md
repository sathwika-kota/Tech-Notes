##### BiPredicate

```java
import java.util.function.*;

public class Main{
      public static void main(String[] args){
         Predicate<Integer> predicateThatChecksEven = x-> x%2 ==0;
         BiPredicate<Integer , Integer> biPredicate = (x,y) -> x % 2 == 0 && y % 2 == 0;
         System.out.println(biPredicate.test(2,4));
         System.out.println(predicateThatChecksEven.test(5));
      
      }
}
```

```java
import java.util.function.BiFunction;
import java.util.function.Function;

public class main{
      public static void main(String[] args){
         Function<String , Integer> function = str -> str.length();
         BiFunction<String , String , Integer> biFunction = (x,y) -> x.length() + y.length();
         System.out.println(biFunction.apply("Hi","Hello")); 
         System.out.println(function.apply("Honey"));    
      }
}
```

##### BiConsumer

```java

import java.util.function.BiConsumer;
import java.util.function.BiFunction;
import java.util.function.Consumer;
import java.util.function.Function;

public class Main {
    public static void main(String[] args) {

        // Function: takes one input, returns one output
        Function<String, Integer> function = str -> str.length();
        System.out.println(function.apply("Hello")); // 5

        // BiFunction: takes two inputs, returns one output
        BiFunction<String, String, Integer> biFunction =
                (x, y) -> x.length() + y.length();
        System.out.println(biFunction.apply("HI", "Hello")); // 2 + 5 = 7

        // Consumer: takes one input, returns nothing
        Consumer<Integer> consumer = x -> {
            System.out.println(x);
        };
        consumer.accept(10);

        // BiConsumer: takes two inputs, returns nothing
        BiConsumer<Integer, Integer> biConsumer = (x, y) -> {
            System.out.println(x + y);
        };
        biConsumer.accept(1, 2); // 3
    }
}


```


