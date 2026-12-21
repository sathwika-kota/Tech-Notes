#### Unary Operator

A functional interface
Takes ONE input
Returns SAME type output

```java
import java.util.function.Function;
import java.util.function.UnaryOperator;

public class Test{
     public static void main(String[] args){
     Function<Integer ,Integer> function1 = x -> x*x;
     Function<String , String> function3 = str -> str.toLowerCase();
     System.out.println(function3.apply("SATHWIKA"));
     
     UnaryOperator<Integer> unaryOperator = x -> x*x;
     System.out.println(unaryOperator.apply(5));

      UnaryOperator<String> unaryOperatorString = str -> str.toLowerCase();
      System.out.println(unaryOperatorString.apply("HONNEYBUNNY"));     
     }
}
```

##### BInaryOperator

A functional interface
Takes TWO inputs
Both inputs and output are the SAME type

```java
import java.util.function.BiFunction;
import java.util.function.BinaryOperator;

public class test{
     public static void main(String[] args){
         BiFunction<String , String , String > biFunction = (str1, str2)-> str1+str2;
         BinaryOperator<String> binaryOperator = (str1,str2)-> str1+str2;
         System.out.println(binaryOperator.apply("hello","World"));
     }
}
```
