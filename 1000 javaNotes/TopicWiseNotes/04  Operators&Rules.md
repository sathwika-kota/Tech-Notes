Date : 2026/1/16

Notes :

# Mixing Data Types in Operators :   

### INT vs DOUBLE

When an int and a double are involved in an arithmetic operation (like addition), Java automatically converts the int to a double. This process, known as widening conversion ,is done to prevent any loss of data, as a double can hold more precise and larger decimal values than an int. The final result of the operation will be a double.             

```java
int a = 5;
double b = 10.1;
double c = a + b; // 'a' (5) is automatically converted to 5.0

// Result: c will be 15.1

```
## AVOIDING OVERFLOW WITH LARGE INT

When multiplying or adding two int numbers, the operation is performed using int arithmetic first. If the mathematical result exceeds the maximum value an int can hold, an integer overflow occurs. This means the result will "wrap around" to a negative number or an incorrect positive number within the int's range. 
  To prevent this, at least one of the operands should be cast to or declared as a long before the operation. This promotes the entire operation to long arithmetic, allowing it to handle larger results.

```java
int a = 438347;
int b = 242223;
// int result = a * b;

// This would cause an overflow, resulting in an incorrect small number.

long aLong = a;   // Convert 'a' to a long
long result = aLong * b;
// Now the multiplication is done using long arithmetic

// Result: The correct large number will be stored in 'result'.

```

## WHAT ARE BITWISE OPERATORS 

- Computers store data in binary (0 and 1) .
- Bitwise operators are used to play with or manipulate these individual bits .
- They are faster than arithmetic operators because they directly apply to the bits of a number .
- Operands for Bitwise Operators:
They can only be applied to integral values such as  **byte,short,int ,long** and They cannot be used with decimal numbers because floating-point number bits are divided into parts (sign , exponent , significant), making direct manipulation difficult .

![[BitwiseOperators.png]]

![[BitwiseOperators_inBinary.png]]
# Operators & Precedence :

![[OperatorsPrecedence.png]]