### VARIABLES NAME CONVERSION : 

- Case Sensitive.
- Can be Letters , Digits , Dollar Signs or Under-Scores.
-  Must begin with a Letter , Dollar Sign / Under-Score.
- Cannot use Java keywords as a variables names. 

### DATA-TYPES :
#### WHOLE NUMBERS : 
 - byte
 - short
 - int
 - long

#### DECIMAL NUMBERS :
 - float
 - double
 
#### CHARACTERS :
- char

#### BOOLEAN:

 - boolean

### To find the Range of the Data-Types :

- MIN_VALUE
-  MAX_VALUE
```java
class ShortExample {
    public static void main(String[] args) {
        System.out.println("short MIN_VALUE = " + Short.MIN_VALUE);
        System.out.println("short MAX_VALUE = " + Short.MAX_VALUE);
    }
}

```

###  FLOAT VS DOUBLE :  

    float Num = 12345678f
    double Num2 = 123456789

if no "f" is written then by default java assumes it as double.
Decimal precision in float is 7 & double is 17.

### LONG VS INT :

    int Age = 234567898
    long Age2 = 2345678l

if no "l" is written then by default java consider's it has int.

##### Characters in memory (java) are stored in the form of numbers 

```java
class CharExample {
    public static void main(String[] args) {

        char initial = 'A';

        System.out.println(initial);        // prints character
        System.out.println((int) initial);  // prints ASCII/Unicode value
    }
}

```

```java
class CharacterExample {
    public static void main(String[] args) {

        char initial = 'z';

        System.out.println(initial);

        System.out.println((int) Character.MIN_VALUE);
        System.out.println((int) Character.MAX_VALUE);
    }
}

```

```java
class HeartExample {
    public static void main(String[] args) {

        char heart = (char) 10084;

        System.out.println(heart);
        System.out.println((int) heart);
    }
}

```

even unicode also  =>  '\u27764'


# TYPE CONVERSIONS :

## Implicit Conversions :

Smaller values can be directly assigned to its bigger value.

```java
class PrimitiveWidening {
    public static void main(String[] args) {

        byte byteValue = 10;        // 1 byte
        short shortValue = byteValue; // 2 bytes
        int intValue = shortValue;    // 4 bytes
        long longValue = intValue;    // 8 bytes
        float floatValue = longValue; // 4 bytes
        double doubleValue = floatValue; // 8 bytes

        System.out.println("int: " + intValue);
        System.out.println("long: " + longValue);
        System.out.println("float: " + floatValue);
        System.out.println("double: " + doubleValue);
    }
}

```

## Explicit Conversions :

This is explicit conversion / narrowing conversion. ( occurance of data loss happens in this case).

```java
class NarrowingConversion {
    public static void main(String[] args) {

        double doubleValue = 123.456;

        float floatValue = (float) doubleValue;   // double → float
        long longValue = (long) floatValue;       // float → long
        int intValue = (int) longValue;            // long → int

        System.out.println("double: " + doubleValue);
        System.out.println("float: " + floatValue);
        System.out.println("long: " + longValue);
        System.out.println("int: " + intValue);
    }
}

```
