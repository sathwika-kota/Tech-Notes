##### Function<T, R>
is a functional interfaces

Takes one input
Returns one output

T → input type
 R → return type

**andThen** : do this, then that
**compose** : do that first, then this
**identity**: return the same input

```java
import java.util.function.Function;

public class Main{
     public static void main(String [] args){
     
     Function<Integer , Integer> function1 = x -> 2*x;
     Function<Integer , Integer> function2 = x -> x*x*x;
     
     System.out.println(function1.andThen(function2).apply(3));
     System.out.println(function2.andThen(function1).apply(3));
     
     System.out.println(function1.compose(function2).apply(3));
     
     Function<String , String> identityFunction = Function.identity();
     System.out.println(identityFunction.apply("vipul"));
     }
}
```
