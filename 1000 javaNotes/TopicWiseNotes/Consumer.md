Consumer is a functional interface that
accepts input and returns nothing
 
Consumer is two types :

```java
import java.util.function.Consumer;

public class main{
     public static void main(String[] args){
     Consumer<String> consumer = s -> System.out.println(s);
     consumer.accept("Vipul");
     }
}
```

```java
import java.util.Arrays;
import java.util.List;
import java.util.function.Consumer;

public class Main{
      public static void main(String[] args){
          Consumer<String> consumer = s->System.out.println(s);
          Consumer<List<Integer>> listConsumer = li -> {
          for(Integer i: li){
          System.out.println(i+100);
          }
          };
          listConsumer.accept(Arrays.asList(1,2,3,4));
      }
}
```
