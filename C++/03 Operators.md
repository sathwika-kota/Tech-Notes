### Arithmetic Operators
```C++
#include <iostream>

int main() {
    int a = 10;
    int b = 3;

    // Addition
    std::cout << "a + b = " << (a + b) << std::endl;
    // Subtraction
    std::cout << "a - b = " << (a - b) << std::endl;
    // Multiplication
    std::cout << "a * b = " << (a * b) << std::endl;
    // Division (integer division, since a and b are int)
    std::cout << "a / b = " << (a / b) << std::endl;
    // Modulo (remainder of integer division)
    std::cout << "a % b = " << (a % b) << std::endl;
    // Increment
    int c = a;
    c++;  // same as c = c + 1
    std::cout << "a++ -> c = " << c << std::endl;
    // Decrement
    int d = a;
    d--;  // same as d = d - 1
    std::cout << "a-- -> d = " << d << std::endl;

    return 0;
}
```
0/P :
```
a + b = 13
a - b = 7
a * b = 30
a / b = 3
a % b = 1
a++ -> c = 11
a-- -> d = 9
```

#### IMP
- The `Modulo operator`(%) operator should only be used with integers. Other operators can also be used with floating point values.
- `++a` the value of the variable is incremented first and then it is used in the program.
-  `a++` the value of the variable is assigned first and then it is incremented. 
- Similarly happens for the decrement operator.

### Relational Operators
```C++
#include <iostream>
using namespace std;

int main() {
    int a = 6, b = 4;

    // Equal operator
    cout << "a == b is " << (a == b) << endl;
    // Greater than operator
    cout << "a > b is " << (a > b) << endl;
    // Greater than Equal to operator
    cout << "a >= b is " << (a >= b) << endl;
    //  Lesser than operator
    cout << "a < b is " << (a < b) << endl;
    // Lesser than Equal to operator
    cout << "a <= b is " << (a <= b) << endl;
    // Not equal to operator
    cout << "a != b is " << (a != b);

    return 0;
}
```
O/P :
```
a == b is 0
a > b is 1
a >= b is 1
a < b is 0
a <= b is 0
a != b is 1
```

## Logical Operators
```C++
#include <iostream>
using namespace std;

int main() {
    int a = 6, b = 4;

    // Logical AND operator
    cout << "a && b is " << (a && b) << endl;
    // Logical OR operator
    cout << "a || b is " << (a || b) << endl;
    // Logical NOT operator
    cout << "!b is " << (!b);

    return 0;
}
```

```
a && b is 1
a || b is 1
!b is 0
```

## ***Bitwise Operators***
```C++
#include <iostream>
using namespace std;

int main() {
    int a = 6, b = 4;

    // Binary AND operator
    cout << "a & b is " << (a & b) << endl;

    // Binary OR operator
    cout << "a | b is " << (a | b) << endl;

    // Binary XOR operator
    cout << "a ^ b is " << (a ^ b) << endl;

    // Left Shift operator
    cout << "a << 1 is " << (a << 1) << endl;

    // Right Shift operator
    cout << "a >> 1 is " << (a >> 1) << endl;

    // One’s Complement operator
    cout << "~(a) is " << ~(a);

    return 0;
}
```
O/P :
```
a & b is 4
a | b is 6
a ^ b is 2
a<<1 is 12
a>>1 is 3
~(a) is -7
```

## ***Assignment Operator***
```C++
#include <iostream>
using namespace std;

int main() {
    int a = 6, b = 4;

    // Assignment Operator.
    cout << "a = " << a << endl;
  
    //  Add and Assignment Operator.
    cout << "a += b is " << (a += b) << endl;
  
    // Subtract and Assignment Operator.
    cout << "a -= b is " << (a -= b) << endl;
  
    //  Multiply and Assignment Operator.
    cout << "a *= b is " << (a *= b) << endl;
  
    //  Divide and Assignment Operator.
    cout << "a /= b is " << (a /= b);

    return 0;
}
```

```
a = 6
a += b is 10
a -= b is 6
a *= b is 24
a /= b is 6
```

## Ternary Operator
```C++
Expression1 ? Expression2 : Expression3
```

```C++
#include <iostream>
using namespace std;

int main() {
    int a = 3, b = 4;

    // Conditional Operator
    int result = (a < b) ? b : a;
    cout << "The greatest number "
          "is " << result;

    return 0;
}
```

## Miscellaneous Operators
sizeof()  =>
```C++
sizeof (char);
sizeof (var_name);`
```

Comma Operator (,) =>
```C++
 int n = (m+1, m-2, m+5);
int a, b, c;
```

Address of Operator (&) =>
```C++
 &var_name;`
```

Dot Operator(.) =>
```C++
obj.member;
```

Arrow Operator(->)   => 
```C++
sptr -> member;
```

casting operators    =>   
```c++
(float)x
static_cast<float>(x)
```


***Notes***
```
In C++ sizeof is a compile-time unary operator.
In C++, :: (scope resolution operator) cannot be overloaded.
In C++, the << operator performs a bitwise left shift in expressions, while in streams, it is used for output
```

![178](https://image.slidesharecdn.com/operatorprecedenceandassociativity-200303091819/75/Operator-precedence-and-associativity-6-2048.jpg)
