```java
public class Test{
     public static void main(String[] args){
        String name = getName(2);
        System.out.println(name.toUpperCase());
}
public static String getName(int id){
    return null;
}
}
```
gives null pointer Exception

```java
public class Test{
     public static void main(String[] args){
        String name = getName(2);
        System.out.println(name.toUpperCase());
}
public static String getName(int id){
    return "Ram";
}
}
```

Using Optional
```java
import java.util.Optional;
public class Test{
     public static void main(String[] args){
        Optional<String> name = getName(2);
        if(name.isPresent()){
        System.out.println(name);
        }
}
public static Optional<String> getName(int id){
    String name = "Ram";
    return Optional.of(name);
  }
}
```

using isPresent => returns boolean value 
```java
import java.util.Optional;
public class Test{
     public static void main(String[] args){
        Optional<String> name = getName(2);
        if(name.isPresent()){
        System.out.println(name.get());
        }
}
public static Optional<String> getName(int id){
    String name = "Ram";
    return Optional.of(name);
  }
}
```

using ifPresent
```java
import java.util.Optional;
public class Test{
     public static void main(String[] args){
        Optional<String> name = getName(2);
        if(name.isPresent()){
        System.out.println(name.get());
        }
        name.ifPresent(x-> System.out.println(x));
}
public static Optional<String> getName(int id){
    String name = "Ram";
    return Optional.of(name);
  }
}
```

using Method reference
```java
import java.util.Optional;
public class Test{
     public static void main(String[] args){
        Optional<String> name = getName(2);
        if(name.isPresent()){
        System.out.println(name.get());
        }
        name.ifPresent(System.out::println);
}
public static Optional<String> getName(int id){
    String name = null;
    return Optional.of(name);
  }
}
```
though after using optional still we get error 
y?
cuz we used **Optional.of** instead of **optional.ofNullable**

```java
import java.util.Optional;
public class Test{
     public static void main(String[] args){
        Optional<String> name = getName(2);
        if(name.isPresent()){
        System.out.println(name.get());
        }
        name.ifPresent(System.out::println);
}
public static Optional<String> getName(int id){
    String name = null;
    return Optional.ofNullable(name);
  }
}
```

using empty()
```java
import java.util.Optional;
public class Test{
     public static void main(String[] args){
        Optional<String> name = getName(2);
        if(name.isPresent()){
        System.out.println(name.get());
        }
        name.ifPresent(System.out::println);
}
public static Optional<String> getName(int id){
    return Optional.empty();
  }
}
```

```java
import java.util.Optional;
public class Test{
     public static void main(String[] args){
        Optional<String> name = getName(2);
        String nameTobeused = name.isPresent() ? name.get() :"NA";
        System.out.println(nameTobeused);
       
}
public static Optional<String> getName(int id){
    return Optional.empty();
  }
}
```

**OrElse()**
```java
import java.util.Optional;
public class Test{
     public static void main(String[] args){
        Optional<String> name = getName(2);
        String nameTobeused = name.orElse("NA");
        System.out.println(nameTobeused);
       
}
public static Optional<String> getName(int id){
    return Optional.empty();
  }
}
```

**OrElse()**
```java
import java.util.Optional;
public class Test{
     public static void main(String[] args){
        Optional<String> name = getName(2);
        String nameTobeused = name.orElse("NA");
        System.out.println(nameTobeused);
       
}
public static Optional<String> getName(int id){
    return Optional.of("Shyam");
  }
}
```

**OrElseGet()**
```java
import java.util.Optional;
public class Test{
     public static void main(String[] args){
        Optional<String> name = getName(2);
        String nameTobeused = name.orElseGet(()->"NA");
        System.out.println(nameTobeused);
       
}
public static Optional<String> getName(int id){
    return Optional.of("Shyam");
  }
}
```

**orElseThrow**
```java
import java.util.Optional;
import java.util.NoSuchElementException;
public class Test{
     public static void main(String[] args){
        Optional<String> name = getName(2);
        String nameTobeused = name.orElseThrow(()-> new NoSuchElementException());
        System.out.println(nameTobeused);
       
}
public static Optional<String> getName(int id){
    return Optional.of("Shyam");
  }
}
```

```java
import java.util.Optional;
import java.util.NoSuchElementException;
public class Test{
     public static void main(String[] args){
        Optional<String> name = getName(2);
            String nameToBeUsed = name.orElseThrow(
                () -> new NoSuchElementException("Name not found")
        );

        System.out.println(nameToBeUsed);
       
}
public static Optional<String> getName(int id){
    return Optional.empty();
  }
}
```
u get error for this ,
Because you wrote:
`return Optional.empty();`
No matter what id is.
So there is NEVER a value.
Same reason for the below also;

```java
import java.util.Optional;
import java.util.NoSuchElementException;
public class Test{
     public static void main(String[] args){
        Optional<String> name = getName(2);
        String nameTobeused = name.orElseThrow(NoSuchElementException::new);
        System.out.println(nameTobeused);
       
}
public static Optional<String> getName(int id){
    return Optional.empty();
  }
}
```
 
 used **map**
```java
import java.util.Optional;

public class Test {
    public static void main(String[] args) {

        Optional<String> name = getName(2);

        Optional<String> optional1 = name.map(x -> x.toUpperCase());
        optional1.ifPresent(System.out::println);
        
        Optional<Integer> optional12 = name.map(x -> x.length());
        optional12.ifPresent(System.out::println);
    }

    public static Optional<String> getName(int id) {
        return Optional.of("ram");
    }
}

```

