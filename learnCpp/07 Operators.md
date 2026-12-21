## Operator precedence and associativity (lesson 6.1)

For a compound expression like `4 + 2 * 3`, the compiler must first decide **how operands are grouped** (at compile time), then compute the values.

| Concept | Meaning |
|---|---|
| **Precedence** | Operators with a **higher precedence level** group with their operands first. `*` `/` (level 5) beat `+` `-` (level 6). |
| **Associativity** | When adjacent operators have the **same precedence**, this decides the direction. `7 - 4 - 1` is `(7 - 4) - 1` (**L->R**). |

```mermaid
flowchart LR
    A["4 + 2 * 3"] -->|"* has higher precedence"| B["4 + (2 * 3)"]
    B --> C["10"]
```

### Precedence cheat sheet (1 = highest, 17 = lowest)

| Level | Operators | Assoc. |
|---|---|---|
| 1 | `::` | L->R |
| 2 | `()` `[]` `.` `->` postfix `++` `--` casts | L->R |
| 3 | unary `+` `-`, prefix `++` `--`, `!`, `~`, `sizeof`, `&`, `*`, `new`, `delete` | **R->L** |
| 5 | `*` `/` `%` | L->R |
| 6 | `+` `-` | L->R |
| 7 | `<<` `>>` | L->R |
| 9 | `<` `<=` `>` `>=` | L->R |
| 10 | `==` `!=` | L->R |
| 14 | `&&` | L->R |
| 15 | `\|\|` | L->R |
| 16 | `?:` and all assignments (`=` `+=` `-=`...) | **R->L** |
| 17 | `,` (comma) | L->R |

> [!note]
> C++ has **no exponent operator** (`^` is bitwise XOR). See 6.3.

### Parenthesize

> [!tip] Best practice
> - Use parentheses to make non-trivial compound expressions clear. Rule of thumb: **parenthesize everything except `+ - * /`**.
> - With a **single assignment** (and no comma), the right side doesn't need parentheses: `x = (y || z) && w;` is fine.
> - Multiple assignments still benefit from them: `x = (y *= z);`

### Order of evaluation is mostly unspecified

| Term | Meaning |
|---|---|
| **Value computation** | Executing the operators to produce a value (controlled by precedence and associativity) |
| **Evaluation** | Evaluating the **operands** (and function arguments), in **any order** |

`a * b + c * d` groups as `(a * b) + (c * d)`, but the compiler may evaluate `a`, `b`, `c`, `d` in any order.

```cpp
printCalculation(getValue(), getValue(), getValue());   // argument order unspecified
```

GCC evaluates arguments **right to left** and Clang **left to right**, so the same program can print different results. Fix it with separate statements:

```cpp
int a{ getValue() };
int b{ getValue() };
int c{ getValue() };
printCalculation(a, b, c);
```

> [!warning]
> **Precedence and associativity do not set evaluation order.** They only decide grouping. Don't write code that depends on operand or argument evaluation order.

### Quiz answers

| Expression | Parenthesized |
|---|---|
| `x = 3 + 4 + 5;` | `x = ((3 + 4) + 5);` |
| `x = y = z;` | `x = (y = z);` |
| `z *= ++y + 5;` | `z *= ((++y) + 5);` |
| `a \|\| b && c \|\| d;` | `((a \|\| (b && c)) \|\| d);` |

---

## Arithmetic operators (lesson 6.2)

**Unary:** `+x` (the value, rarely needed) and `-x` (negation). Put them right before the operand. `5 - -3` has a binary minus followed by a unary minus.

**Binary:** `+` `-` `*` `/` `%`.

### Integer vs floating point division

```mermaid
flowchart TD
    A["x / y"] --> B{"Is either operand floating point?"}
    B -->|"Yes"| C["Floating point division: fraction kept (7.0 / 4 = 1.75)"]
    B -->|"No, both integers"| D["Integer division: fraction DROPPED (7 / 4 = 1, -7 / 4 = -1)"]
```

To get a fractional result from two integers, **cast one to `double`**:

```cpp
static_cast<double>(x) / y     // 1.75
```

### Dividing by zero

| Case | Result |
|---|---|
| Integer `/ 0` | **Undefined behavior** (likely a crash) |
| Floating point `/ 0.0` | Implementation-defined. On IEEE 754 it gives `Inf` or `NaN`. |

### Arithmetic assignment operators

| Operator | Same as |
|---|---|
| `x += y` | `x = x + y` |
| `x -= y` | `x = x - y` |
| `x *= y` | `x = x * y` |
| `x /= y` | `x = x / y` |
| `x %= y` | `x = x % y` |

**Modifying operators** change their left operand: all **assignment operators** (`=`, `+=`, `<<=`...) and **`++` / `--`**. Most operators just compute a value.

---

## Remainder and exponentiation (lesson 6.3)

### Remainder (`%`)

Returns the **remainder** of integer division (**integers only**): `7 % 4 = 3`, `25 % 7 = 4`.

- `x % y == 0` means `x` is **evenly divisible** by `y`.
- If the second number is larger, the remainder is the first number (`2 % 4 = 2`).
- **The result has the sign of the left operand:** `-6 % 4 = -2`, `6 % -4 = 2`.

> [!warning] "Remainder", not "modulo"
> Mathematical modulo can differ for negative numbers (`-21 modulo 4 = 3`, but `-21 % 4 = -1`).

```cpp
bool isOdd(int x) { return (x % 2) == 1; }   // WRONG for -5 (gives -1)
bool isOdd(int x) { return (x % 2) != 0; }   // correct
```

> [!tip] Best practice
> Compare the result of `%` against **`0`** where possible.

### Exponents

C++ has **no exponent operator**. Use `std::pow` from `<cmath>`:

```cpp
double x{ std::pow(3.0, 4.0) };   // 3 to the 4th power
```

- `pow` works with **`double`**, so results may have rounding errors.
- Integer powers usually **overflow**, so the standard library has no integer version. The lesson provides `powint()` (exponentiation by squaring) and a safer `powint_safe()` that checks for overflow and returns the maximum `int64_t` on overflow.

### Quiz answers

| Question | Answer |
|---|---|
| `6 + 5 * 4 % 3` | `*` and `%` share level 5 and go L->R: `(5 * 4) % 3 = 20 % 3 = 2`, then `6 + 2 =` **8** |
| `isEven` | `constexpr bool isEven(int x) { return (x % 2) == 0; }` (works for negatives, since it compares with 0) |

---

## Increment / decrement and side effects (lesson 6.4)

| Operator | Form | What it does |
|---|---|---|
| **Prefix increment** | `++x` | Increment `x`, then return `x` |
| **Prefix decrement** | `--x` | Decrement `x`, then return `x` |
| **Postfix increment** | `x++` | **Copy** `x`, increment `x`, return the **copy** (old value) |
| **Postfix decrement** | `x--` | Copy `x`, decrement `x`, return the copy |

```cpp
int x{ 5 };
int y{ ++x };   // x = 6, y = 6
int z{ x++ };   // z = 6 (old value), x = 7
```

```mermaid
flowchart LR
    A["int y { ++x }"] --> B["x becomes 6, y gets 6"]
    C["int y { x++ }"] --> D["y gets old value 5, then x becomes 6"]
```

> [!tip] Best practice
> **Prefer the prefix versions** (fewer steps, fewer surprises). Use postfix only when it makes the code significantly clearer.

### Side effects

A **side effect** is an observable effect beyond the return value: changing an object, doing input or output, updating a GUI. The assignment operators and `++` / `--` have side effects that **permanently change** an object. Arithmetic operators just return a value.

### Side effects and evaluation order

```cpp
int value{ add(x, ++x) };   // undefined: add(5, 6) or add(6, 6)?
x + ++x;                    // unspecified: 2 + 2 on GCC/Visual Studio, 1 + 2 on Clang
```

> [!warning]
> - C++ doesn't define the order of evaluation of **function arguments or operands**.
> - **Don't use a variable that has a side effect applied more than once in the same statement.** (A simple `x = x + y` is fine.)

---

## The comma operator (lesson 6.5)

`x, y` **evaluates `x`, then `y`, and returns `y`**.

```cpp
std::cout << (++x, ++y);   // increments both, prints the value of y
```

- Comma has the **lowest precedence of all** operators, lower than assignment:

| Code | Meaning |
|---|---|
| `z = (a, b);` | `z` gets the value of `b` |
| `z = a, b;` | `(z = a), b`: `z` gets `a`, and `b` is evaluated and discarded |

> [!tip] Best practice
> **Avoid the comma operator**, except inside `for` loops. Separate statements are clearer.

**Separator commas are not the comma operator** (parameters, arguments, `int a{1}, b{2};`). There's no need to avoid those, though you shouldn't declare multiple variables on one line.

---

## The conditional operator (lesson 6.6)

The **conditional operator** `?:` (the only ternary operator in C++) is a shorthand `if-else` that is an **expression**.

```cpp
condition ? expression1 : expression2
```

```cpp
max = (x > y) ? x : y;       // same as: if (x > y) max = x; else max = y;
```

```mermaid
flowchart TD
    A["condition ? a : b"] --> B{"condition true?"}
    B -->|"Yes"| C["evaluate a, result is a"]
    B -->|"No"| D["evaluate b, result is b"]
```

### Why it's useful

Because it's an expression, it works where statements can't, such as **initializing a `constexpr` variable**:

```cpp
constexpr int classSize { inBigClassroom ? 30 : 20 };
```

(An `if-else` can't do this, because variables defined inside an `if` or `else` die at the end of that block.) It's also useful for **initializing, assigning, passing, returning or printing** one of two values.

### Parenthesize it

Most operators beat `?:` in precedence, so it often doesn't evaluate as you expect.

```cpp
int z { 10 - x > y ? x : y };           // (10 - x) > y ? x : y  -> 2, NOT 8
std::cout << (x < 0) ? "neg" : "non";   // prints 0! parsed as (cout << (x < 0)) ? ... : ...
```

> [!tip] Best practice
> - **Parenthesize the whole conditional operation** when it's used inside a larger expression: `std::cout << ((x > y) ? x : y);`
> - Consider parenthesizing the **condition** if it contains operators.
> - **Avoid `?:` in complicated expressions.**

### Types must match or convert

```cpp
(true ? 1 : 2)      // OK: both int
(false ? 1 : 2.2)   // OK: int converted to double, gives 2.2
(true ? -1 : 2u)    // surprise: -1 becomes unsigned, prints 4294967295
(x != 5) ? x : "x is 5"   // ERROR: no common type for int and string literal
```

For mismatched types, convert explicitly (e.g. `std::to_string(x)`) or use `if-else`.

---

## Relational operators and floating point comparisons (lesson 6.7)

| Operator | Meaning |
|---|---|
| `>` `<` | greater than, less than |
| `>=` `<=` | greater or equal, less or equal |
| `==` `!=` | equal, not equal |

Each returns `true` (1) or `false` (0).

> [!tip] Best practice
> Don't write `== true` or `== false`: use `if (b)` and `if (!b)`.

### Floating point comparisons are dangerous

Rounding errors make numbers that "should" be equal differ slightly.

```cpp
constexpr double d1{ 100.0 - 99.99 };   // about 0.010000000000005116
constexpr double d2{ 10.0 - 9.99 };     // about 0.0099999999999997868
// d1 > d2, though mathematically both are 0.01
std::cout << (0.3 == 0.2 + 0.1);        // false
```

| Operators | Reliability |
|---|---|
| `<` `>` `<=` `>=` | Fine when the values are **clearly different**. **Unreliable when nearly identical** (acceptable if a wrong answer is harmless, e.g. a game collision). |
| `==` `!=` | **Avoid** if either value was **calculated** |

> [!note] Safe exception
> Comparing a floating point **literal** with a variable of the **same type initialized from a literal** is safe, if the digits stay within the type's precision (6 for `float`, 15 for `double`). Don't compare literals of **different types** (`9.8f == 9.8` is false).

### "Close enough" comparison (optional reading)

Compare using an **epsilon** (a tiny tolerance).

| Method | Verdict |
|---|---|
| **Absolute epsilon**: `std::abs(a - b) <= absEpsilon` | One epsilon can't suit tiny and huge numbers alike |
| **Relative epsilon** (Knuth): `std::abs(a - b) <= max(abs(a), abs(b)) * relEpsilon` | Scales with the numbers, but **fails near zero** |
| **Both combined** | Best general choice |

```cpp
bool approximatelyEqualAbsRel(double a, double b, double absEpsilon, double relEpsilon)
{
    if (std::abs(a - b) <= absEpsilon)     // handles values near zero
        return true;
    return approximatelyEqualRel(a, b, relEpsilon);   // Knuth's method
}
```

A reasonable default is `absEpsilon = 1e-12` and `relEpsilon = 1e-8`. For `!=`, use `!approximatelyEqual...`.

To use these in a `constexpr` context before C++23, replace `std::abs` (not `constexpr` until C++23) with your own `constexpr` absolute value.

---

## Logical operators (lesson 6.8)

| Operator | Symbol | Result |
|---|---|---|
| **NOT** | `!x` | `true` if `x` is false |
| **AND** | `x && y` | `true` only if **both** are true |
| **OR** | `x \|\| y` | `true` if **either or both** are true |

| x | y | `x && y` | `x \|\| y` |
|---|---|---|---|
| false | false | false | false |
| false | true | false | true |
| true | false | false | true |
| true | true | true | true |

### Watch out for these

> [!warning]
> - **NOT has very high precedence:** `!x > y` is `(!x) > y`. Write `!(x > y)`.
> - **Compare against each value:** `value == 0 || 1` is **always true** (the `1` converts to `true`). Write `value == 0 || value == 1`.
> - `&&` and `||` are **not** `&` and `|` (bitwise).

### Short-circuit evaluation

```mermaid
flowchart TD
    A["left && right"] --> B{"Is left false?"}
    B -->|"Yes"| C["Result false, right is NOT evaluated"]
    B -->|"No"| D["Evaluate right"]
    E["left || right"] --> F{"Is left true?"}
    F -->|"Yes"| G["Result true, right is NOT evaluated"]
    F -->|"No"| H["Evaluate right"]
```

```cpp
if (x == 1 && ++y == 2)   // ++y only runs when x == 1!
```

> [!warning]
> Avoid **side effects** in operands of `&&` and `||`. The **left operand is always evaluated first**, which makes these two an exception to the unspecified evaluation order.

### Mixing AND and OR

`&&` has **higher precedence** than `||`.

> [!tip] Best practice
> Parenthesize explicitly: `(a && b) || (c && d)`.

### De Morgan's laws

You can't just distribute `!`. You must **flip AND to OR** (and the reverse):

| Original | Equivalent |
|---|---|
| `!(x && y)` | `!x \|\| !y` |
| `!(x \|\| y)` | `!x && !y` |

### XOR

C++ has no logical XOR (`^` is bitwise). For `bool` operands, **`a != b`** gives XOR (and `a != b != c` is true when an **odd number** are true). For non-bool operands, use `!!a != !!b`.

### Alternative names

`and`, `or`, `not` mean `&&`, `||`, `!`. Most developers prefer the symbols, and so does the lesson.

### Quiz answers

| Expression | Result |
|---|---|
| `(true && true) \|\| false` | **true** |
| `(false && true) \|\| true` | **true** |
| `(false && true) \|\| false \|\| true` | **true** |
| `(5 > 6 \|\| 4 > 3) && (7 > 8)` | **false** (`true && false`) |
| `!(7 > 6 \|\| 3 > 4)` | **false** (`!true`) |

**Rewrite `isEven` with `!` instead of `==`:**

```cpp
bool isEven(int x)
{
    return !(x % 2);   // x % 2 is 0 for even numbers, and !0 is true
}
```

---

## Chapter summary

| Topic                            | Remember                                                                      |
| -------------------------------- | ----------------------------------------------------------------------------- |
| **Precedence and associativity** | Decide grouping only, not evaluation order                                    |
| **Parentheses**                  | Use them to make compound expressions clear                                   |
| **Integer division**             | Drops the fraction. Cast one operand to `double` for a fractional result.     |
| **`%`**                          | Result has the sign of the left operand. Compare against `0`.                 |
| **Exponent**                     | No operator, so use `std::pow` (floating point)                               |
| **`++x` vs `x++`**               | Prefer prefix. Never use a side-effected variable twice in a statement.       |
| **Comma operator**               | Avoid, except in `for` loops                                                  |
| **`?:`**                         | Parenthesize it, and avoid it in complicated expressions                      |
| **Floating point**               | Avoid `==` and `!=` on calculated values. Use an epsilon comparison.          |
| **Logical ops**                  | `&&` and `\|\|` short-circuit. `&&` beats `\|\|`. De Morgan flips AND and OR. |