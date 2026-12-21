Data Types in C++
![data_types_in_c_|385](https://media.geeksforgeeks.org/wp-content/uploads/20260907111741086564/data_types_in_c_.webp)
***Note***: The C++ standard does not specify the exact memory size of data types (int, float, etc.). Their size may vary depending on the compiler and system architecture. The sizes mentioned in this article are common for many modern 64-bit systems but may differ on other platforms.

```c++
#include <iostream>

int main() {
    std::cout << "char:   " << sizeof(char)   << " byte(s)" << std::endl;
    std::cout << "bool:   " << sizeof(bool)   << " byte(s)" << std::endl;
    std::cout << "int:    " << sizeof(int)    << " byte(s)" << std::endl;
    std::cout << "float:  " << sizeof(float)  << " byte(s)" << std::endl;
    std::cout << "double: " << sizeof(double) << " byte(s)" << std::endl;

    return 0;
}
```
o/p:
```
char:   1 byte(s)
bool:   1 byte(s)
int:    4 byte(s)
float:  4 byte(s)
double: 8 byte(s)
```

## Derived Data Types in C++
Derived data types are formed using fundamental data types.
- `Array` - stores multiple values - same type - contiguous memory locations.
- `Pointer` -  stores the memory address of another variable.
- `Reference` - acts as an alias for an existing variable.
- `Functions` used to represent a derived type because they have a specific return type and parameter types.

## User Defined Data Types
User-defined data types allow programmers to create their own data structures.
- `Structure` - Used to groups related variables under one name.
- `Class` - combines data and functions into a single unit.
- `Union` - allows multiple members to share the same memory location.

## Standard Library Types

The C++ Standard Library provides many useful types that are implemented as classes or templates.

|Type|Description|
|---|---|
|`std::string`|Represents a sequence of characters|
|`std::vector`|Dynamic array|
|`std::map`|Stores key-value pairs|

These are not fundamental data types. They are types provided by the C++ Standard Library.

***For example:***
```C++
 #include <string>
 std::string name = "Geeks";
```

## Data Type Modifiers
C++ provides [type modifiers](https://www.geeksforgeeks.org/cpp/cpp-type-modifiers/) that can alter the size, range, or representation of certain fundamental data types. The commonly used modifiers are short, long, signed, and unsigned.

- ***short:*** Specifies a smaller integer type when supported.
- ***long:*** Specifies an integer type with at least as much storage as int.
- ***signed:*** Allows an integer type to represent both positive and negative values.
- ***unsigned:*** Allows an integer type to represent only non-negative values and provides a larger positive range.

### Notes:
```C++
int main() {
    bool a = true;
    bool b = false;
    int c = a + b + 10;
    cout << c;
}
o/p: 
10
In C++, true promotes to 1 and false promotes to 0 when used in arithmetic operations.
```

```C++
int main() {
    const int a;
    a = 10;
    return 0;
}
O/P :
A const variable must be initialized at the time of declaration. Assigning a value later results in a compilation error.
```

```C++
int main() {
    char ch = 65;
    cout << ch << endl;
    return 0;
}
O/p:
A
When an integer value is assigned to a char, it is converted to the corresponding ASCII character. Since 65 represents 'A', the output is 'A'.
```
