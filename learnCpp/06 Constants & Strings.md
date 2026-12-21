## Constant variables 

A **constant** is a value that **can't change** during execution.

| Kind | Meaning |
|---|---|
| **Named constant** | Has an identifier (also called a symbolic constant) |
| **Literal constant** | No identifier (e.g. `5`, `"Hello"`, covered in 5.2) |

```mermaid
flowchart TD
    A["Named constants"] --> B["Constant variables (most common)"]
    A --> C["Object-like macros with substitution text (avoid)"]
    A --> D["Enumerated constants (lesson 13.2)"]
```

### Declaring a `const` variable

```cpp
const double gravity { 9.8 };    // preferred: const before the type
int const sidesInSquare { 4 };   // "east const": okay but less common
```

- `const` is part of the type: `gravity` has type `const double`.
- A const variable **must be initialized** when defined, and **can't be assigned to** afterwards.

```cpp
const double gravity;   // ERROR: must be initialized
gravity = 9.9;          // ERROR: can't change a const
```

- The initializer can be a **non-constant value**:

```cpp
int age{};
std::cin >> age;
const int constAge { age };   // OK
age = 5;                      // OK, age is non-const
constAge = 6;                 // ERROR
```

> [!tip] Naming
> The lesson prefers the **same naming style as normal variables** (e.g. `earthGravity`). Other styles you may see are `EARTH_GRAVITY` (from C) and `kEarthGravity`.

### Const parameters and return values

| Where | Advice |
|---|---|
| **Value parameters** (`void f(const int x)`) | **Don't** use `const`. The parameter is only a copy, and `const` adds clutter. |
| **By-value return types** (`const int getValue()`) | **Don't** use `const`. It's ignored for fundamental types, and can block optimizations for other types. |

(`const` matters a lot later, for pass by reference and by address.)

### Why make variables const

```mermaid
flowchart LR
    A["Make a variable const"] --> B["Fewer bugs (can't be changed by accident)"]
    A --> C["Better compiler optimization"]
    A --> D["Less complexity: no need to track whether it changes"]
```

> [!note] Key insight
> Every moving part adds complexity and risk. Non-const variables are moving parts, and const variables are not.

> [!tip] Best practice
> **Make variables const whenever possible.** The exceptions are by-value parameters and by-value return types.

### Prefer const variables to macros

```cpp
#define MY_NAME "Alex"    // a named constant too, but with problems
```

| Problem with macros | Example |
|---|---|
| **Ignore C++ scoping rules** | `#define gravity 9.8` inside a function replaces every later `gravity` in the file, even a parameter named `gravity`, giving confusing errors |
| **Harder to debug** | The compiler and debugger never see the macro, because it's replaced earlier |
| **Behave differently** from the rest of C++ | Easy to make inadvertent mistakes |

> [!tip] Best practice
> **Prefer constant variables over object-like macros with substitution text.** To share constants across files, see lesson 7.10.

### Type qualifiers

A **type qualifier** is a keyword applied to a type that changes how it behaves. C++ has only two: **`const`** and **`volatile`**. (`volatile` tells the compiler the value may change at any time, and is rarely used.) Together they're called **cv-qualifiers**.

---

## Literals 

**Literals** are values written directly in the code. They're **literal constants** because `5` can never mean anything else.

### The type of a literal

The type is **deduced from the value**, regardless of how you use it.

| Literal | Examples | Default type |
|---|---|---|
| Integer | `5`, `0`, `-3` | `int` |
| Boolean | `true`, `false` | `bool` |
| Floating point | `1.2`, `0.0` | **`double`** (not `float`!) |
| Character | `'a'`, `'\n'` | `char` |
| C-style string | `"Hello, world!"` | `const char[14]` |

### Literal suffixes

Change a literal's type with a suffix.

| Type | Suffix | Result |
|---|---|---|
| Integral | `u` / `U` | `unsigned int` |
| | `l` / `L` | `long` |
| | `ul` / `UL` | `unsigned long` |
| | `ll` / `LL` | `long long` |
| | `ull` / `ULL` | `unsigned long long` |
| | `z` / `Z` (C++23) | signed `std::size_t` |
| | `uz` / `UZ` (C++23) | `std::size_t` |
| Floating point | `f` / `F` | `float` |
| | `l` / `L` | `long double` |
| String | `s` | `std::string` |
| | `sv` | `std::string_view` |

- In most cases you **don't need suffixes, except `f`**.
- Most aren't case sensitive. `s` and `sv` **must be lowercase**, and two `l`s must match (`LL`, not `lL`).
- **Prefer `L` (uppercase)** over `l`, which looks like `1`.

### Integer literals

```cpp
int a { 5 };            // fine
unsigned int b { 6 };   // OK: the int literal 6 is converted
long c { 7 };           // OK: converted
```

### Floating point literals

```cpp
float f { 4.1 };    // WARNING: 4.1 is a double, converted to float
float f { 4.1f };   // OK: matches
double d { 4.1 };   // OK: matches
```

```mermaid
flowchart LR
    A["Literal 4.1 (no suffix)"] --> B["Type: double"]
    B --> C["Initializing a float: converted, possible precision loss, warning"]
```

Two ways to write them:

```cpp
double pi { 3.14159 };       // standard notation (avoid "0." and write 0.0)
double avogadro { 6.02e23 }; // scientific notation
double protonCharge { 1.6e-19 };
```

### String literals

A **string** is a sequence of characters representing text. Strings aren't a fundamental type in C++. C-style strings are inherited from C.

Two things to know about C-style string literals:

| Fact | Detail |
|---|---|
| **Hidden null terminator** | `"hello"` really has 6 characters: `h e l l o \0`. The `\0` (ASCII 0) marks the end. That's why `"Hello, world!"` is `const char[14]`. |
| **They are objects** | Unlike other literals, they're **`const` objects created at program start**, existing for the **whole program**. (`std::string` and `std::string_view` literals create **temporary** objects instead.) |

### Magic numbers

A **magic number** is a literal with an **unclear meaning** or that **may need to change**.

```cpp
const int maxStudentsPerSchool{ numClassrooms * 30 };   // what is 30?
setMax(30);                                             // and this 30?
```

Problems: no context, and changing the value means checking **every** `30` to see which ones to update.

**Fix: use named constants.**

```cpp
const int maxStudentsPerClass { 30 };
const int totalStudents { numClassrooms * maxStudentsPerClass };

const int maxNameLength { 30 };
setMax(maxNameLength);
```

Magic numbers aren't always numbers. `printAppWelcome("MyCalculator")` hides an app name that may change.

**Not magic** (obvious context, unlikely to change):

- `-1`, `0`, `0.0`, `1` in obvious contexts: `int idGenerator { 0 };`
- Obvious conversion factors: `km * 1000`
- Sequential IDs: `printPlayerInfo(1);`

> [!tip] Best practice
> Avoid magic numbers. Use `constexpr` variables instead (lesson 5.6).

---

## Numeral systems 

A **numeral system** is a set of symbols used to represent numbers.

| System | Base | Digits | C++ prefix | Example |
|---|---|---|---|---|
| **Decimal** | 10 | 0 to 9 | none (default) | `12` |
| **Binary** | 2 | 0, 1 | `0b` (C++14) | `0b1100` |
| **Octal** | 8 | 0 to 7 | `0` | `012` (= 10 decimal) |
| **Hexadecimal** | 16 | 0 to 9, A to F | `0x` | `0xF` (= 15) |

> [!warning]
> Octal is rarely used. **Avoid it**, since a leading `0` silently changes the meaning (`012` is 10, not 12).

**Naming:** in non-decimal systems don't say "ten" or "one hundred and one". Say **one-zero** and **one-zero-one**.

```cpp
int x{ 012 };   // octal, prints 10
int y{ 0xF };   // hex, prints 15
```

### Counting side by side

| Decimal | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Binary** | 0 | 1 | 10 | 11 | 100 | 101 | 110 | 111 | 1000 | 1001 | 1010 | 1011 | 1100 | 1101 | 1110 | 1111 | 10000 |
| **Octal** | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 20 |
| **Hex** | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F | 10 |

The pattern is the same in every base: the rightmost digit counts up to (base - 1), then resets to 0 and the digit to its left increments.

### Hexadecimal and binary

**One hex digit = 4 bits**, so **two hex digits = one byte**.

| Hex | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Binary** | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110 | 0111 | 1000 | 1001 | 1010 | 1011 | 1100 | 1101 | 1110 | 1111 |

```mermaid
flowchart LR
    A["0011 1010 0111 1111 1001 1000 0010 0110"] -->|"group of 4 bits = 1 hex digit"| B["3A7F 9826"]
```

Hex is much more concise, so it's used for **memory addresses** and **raw data**.

### Binary literals and digit separators

```cpp
int bin { 0b1011'0010 };       // binary literal (C++14) with a separator
long value { 2'132'673'462 };  // separator makes big numbers readable
```

- Before C++14, people used hex as a workaround (`0x00FF` for `0000 0000 1111 1111`).
- The separator `'` is **purely visual** and **can't come before the first digit** (`0b'1011` is an error).

### Output formats

| Manipulator | Effect |
|---|---|
| `std::dec` | Decimal (the default) |
| `std::hex` | Hexadecimal |
| `std::oct` | Octal |

```cpp
int x { 12 };
std::cout << std::hex << x;   // c
std::cout << x;               // c (still hex)
std::cout << std::oct << x;   // 14
std::cout << std::dec << x;   // 12
```

> [!note]
> Manipulators are **sticky**: they stay in effect until changed.

### Printing binary

`std::cout` has no binary mode, so use **`std::bitset`** (`<bitset>`). The number of bits must be a compile-time constant.

```cpp
#include <bitset>

std::bitset<8> bin1{ 0b1100'0101 };
std::bitset<8> bin2{ 0xC5 };                   // same value
std::cout << bin1 << '\n';                     // 11000101
std::cout << std::bitset<4>{ 0b1010 } << '\n'; // temporary bitset: 1010
```

**Newer way (C++20 / C++23):**

```cpp
#include <format>
#include <print>

std::cout << std::format("{:b}\n", 0b1010);    // 1010
std::cout << std::format("{:#b}\n", 0b1010);   // 0b1010
std::println("{:b} {:#b}", 0b1010, 0b1010);    // C++23: 1010 0b1010
```

> [!warning]
> If you get **"namespace std has no member format"**, your compiler is set to an older standard. Raise it to **C++20/23**. In CMake: `set(CMAKE_CXX_STANDARD 23)`.


---

## Summary

| Topic                 | Remember                                                                                                |
| --------------------- | ------------------------------------------------------------------------------------------------------- |
| **`const`**           | Before the type, initialized at definition, can't be reassigned                                         |
| **Make things const** | Whenever possible, except by-value parameters and returns                                               |
| **Macros vs const**   | Prefer const variables                                                                                  |
| **Literal types**     | `5` is `int`, `5.0` is `double`, `5.0f` is `float`, `"x"` is a C-style string                           |
| **Suffixes**          | Usually unneeded, except `f`. Prefer uppercase `L`.                                                     |
| **Null terminator**   | `"hello"` is 6 chars (`\0` at the end)                                                                  |
| **Magic numbers**     | Replace with named `constexpr` constants                                                                |
| **Prefixes**          | `0b` binary, `0` octal (avoid), `0x` hex                                                                |
| **Output**            | `std::hex` / `std::oct` / `std::dec` for those bases, `std::bitset` or `std::format("{:b}")` for binary |

---
## The as-if rule and compile-time optimization (lesson 5.4)

**Optimization** makes software run more efficiently (faster, or using fewer resources).

| Kind | Done by | Examples |
|---|---|---|
| **By hand** | The programmer, guided by a **profiler** (shows which parts are slow) | Better algorithms, better data storage and access, parallelizing |
| **Automatic** | An **optimizer** in the compiler | Rewriting, reordering or removing statements (`i = i * 2` might become `i <<= 1`) |

Optimizing compilers don't modify your source files. The changes are applied transparently during compilation.

> [!note] Key insight
> Optimizing compilers let you write **readable, maintainable code** without sacrificing performance.

Most compilers default to **no optimization**. IDEs usually enable it for **Release** builds and disable it for **Debug** builds.

### The as-if rule

The compiler may change your program **however it likes**, as long as the **observable behavior** doesn't change.

(One exception: unnecessary copy or move constructor calls may be skipped even when they have observable behavior, see lesson 14.15.)

### Compile-time evaluation

The compiler can evaluate some expressions **at compile time** instead of at runtime. The executable becomes **faster and smaller**, at the cost of slightly slower compilation.

```mermaid
flowchart LR
    A["int x { 3 + 4 };"] -->|"no optimization"| B["3 + 4 is calculated EVERY time the program runs"]
    A -->|"optimization"| C["Compiler calculates 7 once, at compile time"]
```

### Three common optimizations

| Technique | What it does | Before | After |
|---|---|---|---|
| **Constant folding** | Replaces expressions with **literal operands** by their result | `int x { 3 + 4 };` | `int x { 7 };` |
| **Constant propagation** | Replaces **variables known to be constant** with their values | `int x{7}; cout << x;` | `cout << 7;` |
| **Dead code elimination** | Removes code that has **no effect** on behavior | an unused `int x { 7 };` | removed ("optimized out") |

They combine: with `x` = 7 and `y` = 3, `x + y` becomes `7 + 3` (propagation), then `10` (folding).

Constant folding also works on **subexpressions**: `std::cout << 3 + 4` becomes `std::cout << 7`.

### `const` helps the optimizer

A non-const `x` forces the compiler to **prove** it never changes. A `const` variable **guarantees** it, so constant propagation (and optimizing it out entirely) is more likely.

```cpp
const int x { 7 };   // easier to optimize
```

### Why optimization isn't always on

It can make programs **harder to debug**.

- Variables, expressions and function calls may be **rearranged, replaced or removed**.
- In the debugger, a variable that was **optimized out** can't be watched, and a function that was optimized away is **skipped** when stepping.
- At compile time, you have few tools to see what the compiler did.

That's why **Debug builds** leave optimization **off**. If the debugger acts strangely, optimization is the most likely reason.

### Compile-time vs runtime constants (informal terms)

| Term | Examples |
|---|---|
| **Compile-time constant** | Literals, constants whose initializer is a compile-time constant (`const int b { 5 };`) |
| **Runtime constant** | Const function parameters, constants initialized from non-constants (`const int e { a };`), or from function calls (`const int g { five() };`) |

The lesson recommends **avoiding these terms**, because the definitions aren't very useful. Some runtime constants can still be evaluated at compile time, and some "compile-time constants" (`const double d { 1.2 };`) can't be used in compile-time features.

---

## Constant expressions 

Expressions normally evaluate **at runtime**, and some must (`std::cin >> x`, `std::cout << 5`). Under the as-if rule the compiler **may** evaluate others at compile time, but you get no say and no feedback.

Some features **require** an expression that can be evaluated at compile time:

- The initializer of a **`constexpr`** variable
- A **non-type template argument**
- The **length of an array** (`std::array` or a C-style array)

If a constant expression is required but you don't supply one, the compiler **errors**.

### Benefits of compile-time programming

| Benefit | Meaning |
|---|---|
| **Performance** | Smaller, faster programs |
| **Versatility** | Usable where a compile-time value is required (the as-if rule can't guarantee that) |
| **Predictability** | The compiler **halts** if code can't run at compile time, instead of silently using runtime |
| **Quality** | Certain errors are reliably caught at compile time |
| **Quality** | **Undefined behavior is not allowed at compile time**, so the compiler should stop the build |

Foundations of compile-time programming: **constexpr variables** (5.6), **constexpr functions** (F.1), **templates** (11.6) and **`static_assert`** (9.6). All of them use **constant expressions**.

### What is a constant expression?

An expression made only of **literals, constant variables, operators and function calls, all evaluatable at compile time**. Anything else is a **runtime (non-constant) expression**.

> [!note] Key insight
> In a constant expression, **every part** must be evaluatable at compile time.

**Can appear in a constant expression**

- Literals (`5`, `1.2`, `"Hello"`)
- Most operators with constant operands (`3 + 4`, `sizeof(int) + 1`)
- **`const` integral variables** with a constant expression initializer (a historical exception)
- **`constexpr` variables**
- **`constexpr` function calls** with constant arguments

**Cannot appear in a constant expression**

- Non-const variables
- `const` **non-integral** variables (e.g. `const double d { 1.2 };`), so use `constexpr` instead
- Return values of **non-constexpr functions** (even `int five() { return 5; }`)
- **Function parameters** (even in a constexpr function)
- Operators with non-constant operands (`std::cout << 5`)
- `new`, `delete`, `throw`, `typeid` and the comma operator

```cpp
const int a { 5 };           // usable in constant expressions
const int b { a };           // usable
const long c { a + 2 };      // usable
int d { 5 };                 // NOT usable (non-const)
const int e { d };           // NOT usable (non-constant initializer)
const double f { 1.2 };      // NOT usable (not integral)
```

### When are constant expressions actually evaluated at compile time?

Not always. **Only when a constant expression is required.**

```cpp
const int x { 3 + 4 };  // must evaluate at compile time (x is usable in constant expressions)
int y { 3 + 4 };        // MAY evaluate at compile time or runtime
```

| Likelihood | Situation |
|---|---|
| **Never** | A non-constant expression whose values the compiler can't determine at compile time |
| **Possibly** | A non-constant expression the compiler *can* work out (as-if rule) |
| **Likely** | A constant expression where one isn't required |
| **Always** | A constant expression in a context that **requires** one |

**Why not always at compile time?** It makes debugging harder, and it gives the compiler freedom to optimize (or speed up builds).

**Why must compile-time values be constants?** If `x` could change (e.g. `std::cin >> x`), the compiler would have to track when its value is and isn't known, which would be very complex. Constants never change, so the rule stays simple.

### Quiz answers

| Statement | Initializer | The variable |
|---|---|---|
| `char a { 'q' };` | Constant expression | Non-constant |
| `const int b { 0 };` | Constant expression | **Usable in constant expressions** |
| `const double c { 5.0 };` | Constant expression | Not usable (const, but not integral) |
| `const int d { a * 2 };` | Non-constant (`a` isn't const) | Not usable |
| `int e { c + 1.0 };` | Non-constant (`c` isn't usable) | Non-constant |
| `const int f { d * 2 };` | Non-constant (`d` isn't usable) | Not usable |
| `const int g { getNumber() };` | Non-constant | Not usable |
| `const int h{};` | Constant expression (value 0) | **Usable in constant expressions** |

---

## Constexpr variables 

### The problem with `const`

- You can't always tell **at a glance** whether a `const` variable is usable in a constant expression (`const int e { getValue() };`).
- You can't **demand** a compile-time constant: `const` silently creates a runtime constant.
- It doesn't work for **non-integral** types.

### `constexpr`

`constexpr` ("constant expression") **guarantees a compile-time constant**. The initializer **must** be a constant expression, or compilation fails.

```cpp
constexpr double gravity { 9.8 };   // OK
constexpr int sum { 4 + 5 };        // OK
constexpr int something { sum };    // OK

int age{};
std::cin >> age;
constexpr int myAge { age };        // ERROR: age isn't a constant expression
constexpr int f { five() };         // ERROR: non-constexpr function
```

### `const` vs `constexpr`

| | `const` | `constexpr` |
|---|---|---|
| **Meaning** | Value can't change after initialization | Can be **used in constant expressions** |
| **Initializer** | Known at compile time **or** runtime | **Must** be known at compile time |
| **Non-integral types** | Not usable in constant expressions | **Works** |
| **Part of the type?** | Yes | **No** (a `constexpr int` has type `const int`) |

`constexpr` variables are **implicitly const**. The reverse isn't true (except for `const` integral variables with a constant initializer).

```mermaid
flowchart TD
    A["A constant variable"] --> B{"Is the initializer a constant expression?"}
    B -->|"Yes"| C["Use constexpr"]
    B -->|"No (a runtime constant)"| D["Use const"]
```

> [!tip] Best practice
> - Constant with a **constant expression** initializer: **`constexpr`**
> - Constant with a **non-constant** initializer: **`const`**
> - Types like `std::string` and `std::vector` don't fully support `constexpr`. Use `const`, or something like `std::string_view` or `std::array`.

### Function parameters

Parameters are initialized **at runtime**, so:

- `const` parameters are **runtime constants**
- Parameters **can't be `constexpr`**

### A first look at `constexpr` functions

A **constexpr function** can be called in constant expressions.

```cpp
constexpr int cmax(int x, int y) { return (x > y) ? x : y; }

constexpr int m6 { cmax(5, 6) };   // OK: must evaluate at compile time
constexpr int m3 { max(5, 6) };    // ERROR: max() isn't constexpr
```

- Must evaluate at compile time when the context **requires** a constant expression.
- Otherwise it **may** run at compile time (if all arguments are constant) or at runtime.
- Full coverage comes in lesson F.1.

---

## Introduction to `std::string` (lesson 5.7)

C-style string **variables** are awkward and dangerous (no assignment, and copying a longer string into a shorter space is undefined behavior). Avoid them.

Use **`std::string`** (from `<string>`). It's a class type, not a fundamental type.

```cpp
#include <string>

std::string name { "Alex" };   // initialize
name = "John";                 // assign
std::string empty {};          // empty string
```

- A string like `"45"` is **text**, not the number 45, and C++ won't convert automatically.
- `std::cout << name` prints it. An empty string prints nothing.
- It handles **any length** (it requests extra memory at runtime using **dynamic memory allocation**, which makes it flexible but comparatively **slow**).

### Input: `cin` vs `getline`

`std::cin >> name` stops at the **first whitespace**.

```
Enter your full name: John Doe
=> name = "John", " Doe" stays in the buffer
```

Use **`std::getline`** for a full line:

```cpp
std::getline(std::cin >> std::ws, name);
```

```mermaid
flowchart TD
    A["Reading text"] --> B{"Need spaces in the text?"}
    B -->|"No (one word)"| C["std::cin >> name"]
    B -->|"Yes (full line)"| D["std::getline(std::cin >> std::ws, name)"]
```

### `std::ws`

After `std::cin >> choice;`, the **newline stays in the buffer**. A following `getline` sees it and returns an **empty string** immediately.

`std::ws` is an **input manipulator** that **skips leading whitespace**, so `getline` waits for real input.

```cpp
int choice{};
std::cin >> choice;
std::string name{};
std::getline(std::cin >> std::ws, name);   // works
```

| | `operator>>` | `std::getline` |
|---|---|---|
| **Leading whitespace** | Ignored | **Not** ignored (unless you add `std::ws`) |
| **Stops at** | Non-leading whitespace | A **newline** |

> [!tip] Best practice
> Use `std::cin >> std::ws` with **every** `std::getline` call (it isn't remembered between calls).

### Length

`name.length()` returns the number of characters (without the null terminator). It's a **member function** (`object.function()`, not `function(object)`) and returns an **unsigned** value.

```cpp
int length { static_cast<int>(name.length()) };   // avoid signed/unsigned warnings
std::ssize(name);                                  // C++20: signed length
```

### Strings are expensive to copy

Initializing a `std::string` **copies** its contents.

- **Don't pass `std::string` by value.** Prefer a **`std::string_view`** parameter (lesson 5.8).
- Returning by value **is OK** when the return expression is:
  - a **local `std::string` variable**
  - a `std::string` **returned by value** from another function or operator
  - a **temporary** created in the `return` statement
- (This relies on **move semantics**, lesson 16.5.) In other cases avoid returning by value. If returning a C-style literal, use `std::string_view` as the return type.

### Literals and `constexpr`

```cpp
using namespace std::string_literals;
std::cout << "foo\n";    // C-style string literal
std::cout << "goo\n"s;   // std::string literal (lowercase s suffix)
```

- Prefer `using namespace std::string_literals;` (only the string literals) over `std::literals`.
- You rarely need it, since a `std::string` can be initialized from a C-style literal.
- **`constexpr std::string` doesn't work** in C++17 or earlier, and only in very limited cases in C++20/23. Use `std::string_view` for constexpr strings.

### Quiz answer

```cpp
#include <iostream>
#include <string>

int main()
{
    std::cout << "Enter your full name: ";
    std::string name{};
    std::getline(std::cin >> std::ws, name);

    std::cout << "Enter your age: ";
    int age{};
    std::cin >> age;

    int length { static_cast<int>(name.length()) };
    std::cout << "Your age + length of name is: " << age + length << '\n';

    return 0;
}
```

---

## Summary

| Topic | Remember |
|---|---|
| **As-if rule** | The compiler may change anything that doesn't affect observable behavior |
| **Constant folding / propagation / dead code elimination** | Compile-time optimizations |
| **Debug vs Release** | Debug leaves optimization off so the debugger works |
| **Constant expression** | Everything in it is evaluatable at compile time |
| **Guaranteed at compile time** | Only when a constant expression is **required** |
| **`constexpr`** | Variable guaranteed to be a compile-time constant. Use it when the initializer is a constant expression. |
| **`const`** | Fine for runtime constants. Don't use it on value parameters or by-value returns. |
| **`std::string`** | `<string>`, handles any length, `length()` is unsigned |
| **Reading a line** | `std::getline(std::cin >> std::ws, s)` |
| **Pass strings** | Don't pass `std::string` by value (use `std::string_view`) |

---
## Introduction to `std::string_view` (lesson 5.8)

### The problem: copying strings is slow

```cpp
std::string s{ "Hello, world!" };   // copies the literal
void printString(std::string str);  // each call copies again
```

For fundamental types, copying is fast. For `std::string` it's **slow**. If all you do is print a string, each copy is wasted work.

### `std::string_view` (C++17, `<string_view>`)

A **read-only view** of a string that already exists. It makes **no copy**. You can read the string but **can't modify it**.

```cpp
void printSV(std::string_view str)   // a view, no copy
{
    std::cout << str << '\n';
}
```

```mermaid
flowchart LR
    A["std::string: OWNS its own copy of the text"] --- B["Expensive to create or copy"]
    C["std::string_view: only VIEWS text stored elsewhere"] --- D["Cheap to create or copy"]
```

> [!tip] Best practice
> Prefer `std::string_view` over `std::string` for **read-only strings**, especially **function parameters**.

### What it can view

A `std::string_view` can be initialized from a **C-style string**, a **`std::string`**, or another **`std::string_view`**. A `std::string_view` **parameter accepts all three** as arguments.

```cpp
printSV("Hello, world!");     // C-style literal
std::string s2{ "Hello" };
printSV(s2);                  // std::string
std::string_view s3{ s2 };
printSV(s3);                  // std::string_view
```

### `string_view` does NOT implicitly convert to `std::string`

That would silently make an expensive copy. You have to be explicit:

```cpp
void printString(std::string str);
std::string_view sv{ "Hello, world!" };

// printString(sv);                       // ERROR
std::string s{ sv };                      // OK: explicit
printString(static_cast<std::string>(sv)); // OK: explicit cast
```

### Assignment changes what is viewed

Assigning to a view makes it **view a different string**. The old string is not modified.

```cpp
std::string name{ "Alex" };
std::string_view sv{ name };
sv = "John";          // sv now views "John"
std::cout << name;    // still "Alex"
```

### Literals

| Literal | Type |
|---|---|
| `"foo"` | C-style string |
| `"foo"s` | `std::string` (needs `using namespace std::string_literals;`) |
| `"foo"sv` | `std::string_view` (needs `using namespace std::string_view_literals;`) |

Initializing a view from a plain C-style literal is fine, and `sv` must be lowercase.

### `constexpr std::string_view`

Unlike `std::string`, `string_view` **fully supports `constexpr`**. This makes it the **preferred way to define string symbolic constants**.

```cpp
constexpr std::string_view s{ "Hello, world!" };
```

---

## `std::string_view` (part 2) (lesson 5.9)

### Owners vs viewers

| | **Owner** (`std::string`) | **Viewer** (`std::string_view`) |
|---|---|---|
| **Analogy** | Buying a bike | Painting your neighbor's bike through the window |
| **Data** | Has its **own copy** | Looks at data that lives **elsewhere** |
| **Cost** | Expensive (copying, managing, cleaning up) | Cheap |
| **Independence** | Unaffected if the original changes or is destroyed | **Depends on the original** |
| **Control** | Can modify its data | **Read-only** |

> [!note] Key insight
> An initialized object has **no control** over its initializer afterwards. A `std::string` copies it so it doesn't have to worry. "Owner" normally means **sole** owner.

**When is a copy unnecessary?** If the original can't be **destroyed** or **modified** while you use it, and you don't change it yourself, a view is safe. A read-only function parameter satisfies all three, because the argument outlives the call and the function doesn't modify it.

### The danger: dangling views

> [!warning]
> A view depends on the **object being viewed**. If that object is **modified or destroyed** while the view is still in use, the result is **undefined behavior**. A view of a destroyed string is called a **dangling view**.

### Ways to misuse it

```mermaid
flowchart TD
    A["Dangling or invalid view"] --> B["Viewed string goes out of scope and is destroyed"]
    A --> C["Initialized from a temporary: function return value, or a string literal with s suffix"]
    A --> D["The viewed std::string is modified"]
    A --> E["Returning a view of a local variable"]
```

**1. The string goes out of scope**

```cpp
std::string_view sv{};
{
    std::string s{ "Hello, world!" };
    sv = s;
}                          // s destroyed here
std::cout << sv;           // undefined behavior
```

**2. Initialized from a temporary**

```cpp
std::string getName() { std::string s{ "Alex" }; return s; }

std::string_view name{ getName() };   // temporary destroyed at the end of the statement
std::cout << name;                    // undefined behavior

std::string_view name2{ "Alex"s };    // "Alex"s is a temporary std::string: same problem
```

> [!warning]
> Never initialize a `std::string_view` with a **`std::string` literal** (`"..."s`).

Fine: C-style literals, `sv` literals, and a string object **that outlives the view**.

**3. The viewed string is modified**

```cpp
std::string s{ "Hello, world!" };
std::string_view sv{ s };
s = "Hello, a!";           // modifies s, which invalidates sv
std::cout << sv;           // undefined behavior
```

> [!note] Key insight
> **Modifying a `std::string` is likely to invalidate every view of it.** (It may reallocate its memory, or change length so the view shows a wrong substring or garbage.)

### Revalidating a view

Assign it a valid string again:

```cpp
s = "Hello, universe!";    // sv is now invalid
sv = s;                    // revalidated
std::cout << sv;           // prints "Hello, universe!"
```

### Returning a `std::string_view`

Often dangerous, but safe in two main cases.

| Returning | Safe? | Why |
|---|---|---|
| A view of a **local `std::string`** | **No** | The local is destroyed at the end of the function |
| A **C-style string literal** (`return "true";`) | **Yes** | Literals exist for the **whole program** |
| A **`std::string_view` parameter** | **Usually yes** | The caller's objects still exist |

```cpp
std::string_view getBoolName(bool b)
{
    if (b) return "true";   // OK
    return "false";         // OK
}

std::string_view firstAlphabetical(std::string_view s1, std::string_view s2)
{
    if (s1 < s2) return s1;
    return s2;              // OK: views the caller's strings
}
```

> [!warning]
> If an argument is a **temporary**, the returned view must be **used in the same full expression**, because it dangles afterwards.

### View modification functions

A `string_view` has "curtains" that shrink the visible part **without changing the string itself**.

| Function | Effect |
|---|---|
| `remove_prefix(n)` | Removes `n` characters from the **left** of the view |
| `remove_suffix(n)` | Removes `n` characters from the **right** of the view |

```cpp
std::string_view str{ "Peach" };
str.remove_prefix(1);   // "each"
str.remove_suffix(2);   // "ea"
str = "Peach";          // the only way to reset the view
```

This also makes `string_view` handy for viewing a **substring** (a contiguous part of a string, e.g. "now" in "snowball") **without copying**.

### Null termination

| Type | Always null-terminated? |
|---|---|
| C-style string literal | **Yes** |
| `std::string` | **Yes** |
| **`std::string_view`** | **Not necessarily** (a substring like "now" in "snowball" isn't) |

> [!warning]
> Never write code that **assumes a `string_view` is null-terminated**. If you need a null-terminated string, convert it to a `std::string`.

### When to use which

```mermaid
flowchart TD
    A{"Need to modify, own, or store the string?"} -->|"Yes"| B["std::string"]
    A -->|"No, read-only"| C["std::string_view"]
```

**Variables**

| Use `std::string` when you need... | Use `std::string_view` when you need... |
|---|---|
| A string you can **modify** | **Read-only** access to a string that exists elsewhere and **won't be modified or destroyed** while you use it |
| To store **user-inputted** text | A **symbolic constant** for a C-style string |
| To store a function's **`std::string` return value** | To keep viewing the result of a function that returns a C-style string or a non-dangling view |

**Function parameters**

| Type | Use when |
|---|---|
| `std::string_view` | The function needs a **read-only** string, or must work with non-null-terminated strings |
| `std::string` | The function must **modify its own copy** (rare), or you're on C++14 or older and avoiding references |
| `const std::string&` | C++14 or older with a read-only string, or you call functions that need a null-terminated `std::string` |
| `std::string&` | **Out-parameters**, or calling functions that need a non-const `std::string&` |

**Return types**

| Type | Use when |
|---|---|
| `std::string` | Returning a **local `std::string`**, a **parameter**, or a **by-value** result of another call |
| `std::string_view` | Returning a **C-style literal**, or a **`std::string_view` parameter** (and accessors for a `string_view` member) |
| `const std::string&` / `std::string&` | Returning a reference parameter, an accessor for a `std::string` member, or a static `const std::string` |

### Things to remember

**`std::string`**

- Initializing and copying is **expensive**, so avoid it.
- **Don't pass by value** (it copies).
- Avoid short-lived `std::string` objects.
- **Modifying** it invalidates views of it.
- **Returning a local `std::string` by value is okay.**

**`std::string_view`**

- Mainly for **string function parameters** and **returning string literals**.
- Setting it to a **C-style literal is always safe**.
- When the string is **destroyed**, all views of it become **invalid**.
- Using an invalid view (except to **reassign** it) is **undefined behavior**.
- It **may not be null-terminated**.

---

## Summary

| Topic | Remember |
|---|---|
| **`std::string`** | Owns and copies its data. Flexible but slow to copy. |
| **`std::string_view`** | Read-only, no copy, depends on the original string |
| **Prefer** | `string_view` for read-only parameters |
| **Conversion** | `string_view` to `string` must be explicit |
| **`constexpr`** | `constexpr std::string_view` works (not `std::string`) |
| **Dangling views** | Caused by a destroyed or modified string, a temporary initializer, or returning a view of a local |
| **Fix** | Reassign the view (`sv = s;`) |
| **Never** | Initialize a view with `"..."s`, or assume null termination |-

---
