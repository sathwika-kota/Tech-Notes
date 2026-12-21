
### Bits, bytes and memory addresses

| Term | Meaning |
|---|---|
| **Bit** | The smallest unit of memory: `0` or `1` (like a light switch, on or off) |
| **Byte** | A group of bits operated on as a unit. The modern standard is **8 bits**. |
| **Memory address** | Identifies a location in memory (like a street address for a house) |

Each **address holds 1 byte**, not 1 bit. There are a limited number of addresses, and bit-by-bit access is rarely needed.

```mermaid
flowchart LR
    A["Bit: 0 or 1"] -->|"8 bits"| B["Byte (one memory address)"]
    B --> C["Many sequential addresses = RAM"]
```

> [!note] Key insight
> In C++ we typically work with **byte-sized chunks** of data. Some old or unusual machines use other byte sizes, but the lessons assume **8 bits**.

### Data types

All data in memory is just bits. A **data type** (type) tells the compiler **how to interpret** those bits.

```mermaid
flowchart LR
    A["Value 65 (int)"] -->|"encode"| B["Bits: 0100 0001 (stored in memory)"]
    B -->|"decode, using the type"| A
```

The compiler and CPU handle the conversion in both directions. **Your job is to pick the type that best matches your use.**

### Fundamental data types

The predefined types built into C++ (also called **basic** or **primitive** types).

| Types | Category | Meaning | Example |
|---|---|---|---|
| `float`, `double`, `long double` | Floating point | A number with a **fractional part** | `3.14159` |
| `bool` | Integral (Boolean) | `true` or `false` | `true` |
| `char`, `wchar_t`, `char8_t` (C++20), `char16_t`, `char32_t` (C++11) | Integral (character) | A single character of text | `'c'` |
| `short`, `int`, `long`, `long long` (C++11) | Integral (integer) | Whole numbers, positive, negative and 0 | `64` |
| `std::nullptr_t` (C++11) | Null pointer | A null pointer | `nullptr` |
| `void` | Void | No type | n/a |

### Integer vs integral

| Term | Includes |
|---|---|
| **Standard integer types** | `short`, `int`, `long`, `long long` (and their `signed` and `unsigned` forms) |
| **Integral types** | `bool` + all `char` types + the standard integer types |

- Every integral type is **stored as an integer** in memory.
- Only the **standard integer types** are **printed as integers** by `std::cout`. `bool` and `char` print differently (covered in their own lessons).
- Technically "integer types" is a synonym for "integral types", but in practice it usually means the **standard integer types**.
- **`enum` and `enum class` are not integral types**, because only fundamental types count.

### Sets of types in C++

```mermaid
flowchart TD
    A["C++ types"] --> B["Built into the language (no header needed)"]
    A --> C["Standard library types (header required)"]
    B --> D["Fundamental types: int, double, char, bool..."]
    B --> E["Compound types: more complex and user-defined (lesson 12.1)"]
    C --> F["std::string, and many more"]
```

- The difference between fundamental and compound types isn't very important, so it's fine to treat them as one set.
- **Strings** are **not** a fundamental type. In modern C++ they're a **standard library** type (`std::string`, lesson 5.7).
- Avoid the term **"built-in type"**. It's used inconsistently (sometimes fundamental only, sometimes fundamental + compound).

### The `_t` suffix

`_t` means **"type"** and is common in newer type names (e.g. `std::nullptr_t`). It's a **hint, not a rule**: many types don't have it.


## Void (lesson 4.2)

**`void` means "no type".** It's an **incomplete type**: declared, but not defined, so the compiler can't know how much memory it needs. Incomplete types **can't be instantiated**.

```cpp
void value;   // ERROR: can't define a variable of type void
```

### Uses of `void`

```mermaid
flowchart TD
    V["void"] --> A["Function that returns no value"]
    V --> B["Deprecated: no-parameter function, as in C"]
    V --> C["Void pointers (advanced, lesson 19.5)"]
```

**1. Functions that don't return a value**

```cpp
void writeValue(int x)
{
    std::cout << "The value of x is: " << x << '\n';
}                               // no return statement needed

void noReturn(int x)
{
    return 5;                   // ERROR: 'void' function returning a value
}
```

**2. Deprecated: no parameters**

C uses `void` to mean "no parameters". It still compiles in C++, but is **deprecated**.

```cpp
int getValue(void) { ... }      // C style, avoid
int getValue()     { ... }      // C++ style, preferred
```

> [!tip] Best practice
> Use an **empty parameter list**, not `void`, for a function with no parameters.

---

## Object sizes and the `sizeof` operator (lesson 4.3)

### Object sizes

Most objects use **more than 1 byte** (1, 2, 4, 8 or more consecutive addresses). The size depends on the **data type**. The compiler hides this from you, since it knows how many bytes to fetch for each variable.

### Why size matters

**1. More bits means more possible values.** `n` bits can hold **2^n unique values**.

| Bits | Unique values |
|---|---|
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 8 (1 byte) | 256 |
| 16 (2 bytes) | 65,536 |

```mermaid
flowchart LR
    A["Bigger object"] --> B["More bits"]
    B --> C["More unique values it can store"]
```

**2. Memory is finite.** Every object uses memory while it exists. This rarely matters, but it can for programs with huge amounts of data (e.g. millions of polygons).

> [!note] Key insight
> Beginners over-focus on using as little memory as possible, which usually makes a **negligible** difference. Write **maintainable code** and optimize only where the benefit is substantial. (So no, don't shrink an `int` to a smaller type just because the value is small.)

### Sizes aren't fixed by the standard

The standard **doesn't define exact sizes**. It only sets **minimums**:

- An object occupies **at least 1 byte** (so it has its own address).
- A byte is **at least 8 bits**.
- Minimum sizes: `char` **8**, `short` **16**, `int` **16**, `long` **32**, `long long` **64** bits.
- `char` and `char8_t` are **exactly 1 byte**.

The lessons assume: a byte is **8 bits**, memory is **byte addressable**, floating point is **IEEE-754**, and the machine is **32-bit or 64-bit**.

| Category | Type | Minimum | Typical |
|---|---|---|---|
| **Boolean** | `bool` | 1 byte | 1 byte |
| **Character** | `char` | 1 byte (exactly) | 1 byte |
| | `wchar_t` | 1 byte | 2 or 4 bytes |
| | `char8_t` | 1 byte | 1 byte |
| | `char16_t` | 2 bytes | 2 bytes |
| | `char32_t` | 4 bytes | 4 bytes |
| **Integral** | `short` | 2 bytes | 2 bytes |
| | `int` | 2 bytes | **4 bytes** |
| | `long` | 4 bytes | 4 or 8 bytes |
| | `long long` | 8 bytes | 8 bytes |
| **Floating point** | `float` | 4 bytes | 4 bytes |
| | `double` | 8 bytes | 8 bytes |
| | `long double` | 8 bytes | 8, 12 or 16 bytes |
| **Pointer** | `std::nullptr_t` | 4 bytes | 4 or 8 bytes |

> [!tip] Portability
> Don't assume a type is bigger than its **minimum** size. If your code needs a larger size (e.g. `int` at least 4 bytes), use **`static_assert`** so the build fails on machines where that isn't true (lesson 9.6).

"Size of a type" really means the size of **an object of that type**.

### The `sizeof` operator

`sizeof` is a **unary operator** that takes a **type or a variable** and returns its size **in bytes**.

```cpp
#include <iostream>

int main()
{
    std::cout << sizeof(int) << '\n';      // size of a type
    int x{};
    std::cout << sizeof(x) << '\n';        // size of a variable: 4
}
```

Sample output (varies by compiler, architecture, OS and 32/64-bit settings):

```
bool:           1 bytes
char:           1 bytes
short:          2 bytes
int:            4 bytes
long:           4 bytes
long long:      8 bytes
float:          4 bytes
double:         8 bytes
long double:    8 bytes
```

The program also uses `CHAR_BIT` from `<climits>` (bits in a byte) and `std::setw` from `<iomanip>` (column width).

| Fact | Detail |
|---|---|
| `sizeof(void)` | **Compile error** (incomplete type). GCC with extensions on allows it and returns 1, so disable extensions. |
| Dynamic memory | `sizeof` does **not** count dynamically allocated memory an object uses |

### Performance

Fundamental types are **fast**, so copying and using them is rarely a concern.

> [!note]
> **Smaller isn't always faster.** CPUs are often optimized for a particular size (e.g. 32 bits), so a 32-bit `int` can beat a 16-bit `short` or an 8-bit `char`.

## Signed integers 

An **integer** holds positive and negative whole numbers, including 0. A number's **sign** is whether it is positive, negative or zero. Integers are **signed by default**, so the sign is stored as part of the value.

| Type        | Minimum size       | Note                                     |
| ----------- | ------------------ | ---------------------------------------- |
| `short`     | 16 bits            |                                          |
| `int`       | 16 bits (2power 4) | Typically **32 bits** on modern machines |
| `long`      | 32 bits            |                                          |
| `long long` | 64 bits            |                                          |

Only minimum sizes are guaranteed (see lesson 4.3).

> [!tip] Best practice
> Use the **short names** (`short`, `long`, `long long`), not `short int` or `long int`, which are easy to confuse with plain `int`. Don't write `signed` either, because it's redundant.

```cpp
short s;
int i;
long l;
long long ll;
```

### Ranges

The **range** is the set of values a type can hold. It depends on **size** and **signedness**. An n-bit signed integer holds **-(2^(n-1)) to 2^(n-1) - 1**.

| Size | Signed range |
|---|---|
| 8-bit | -128 to 127 |
| 16-bit | -32,768 to 32,767 |
| 32-bit | -2,147,483,648 to 2,147,483,647 |
| 64-bit | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |

For the math inclined, an n-bit signed variable has a range of -(2^(n-1) to (2^(n-1)-1.

These assume **two's complement**, the standard on modern machines and required since C++20.

### Overflow

A value outside the range can't be stored. For **signed** integers this is **undefined behavior**.

```cpp
int x { 2'147'483'647 };   // maximum 32-bit value
x = x + 1;                 // overflow: undefined behavior (may print -2147483648)
```

> [!warning]
> Overflow loses information and is almost never what you want. If a value might not fit, use a **type with a bigger range**.

### Integer division

Dividing two integers gives an **integer**. The fractional part is **dropped, not rounded**.

| Expression | Result |
|---|---|
| `20 / 4` | `5` |
| `8 / 5` | `1` (1.6 with the fraction dropped) |
| `-8 / 5` | `-1` |

> [!warning]
> Assigning the result to a `float` doesn't help: `float x = 8 / 5;` is still `1`, because the integer division happens **first**. Make at least one operand floating point (`8.0 / 5`) to get a fractional result (lesson 6.2).

---
## Unsigned integers, and why to avoid them

**Unsigned** integers hold only **non-negative** whole numbers. Use the `unsigned` keyword, placed before the type.

```cpp
unsigned short us;
unsigned int ui;
unsigned long ul;
unsigned long long ull;
```

| Size | Unsigned range |
|---|---|
| 8-bit | 0 to 255 |
| 16-bit | 0 to 65,535 |
| 32-bit | 0 to 4,294,967,295 |
| 64-bit | 0 to 18,446,744,073,709,551,615 |

An n-bit unsigned integer holds **0 to 2^n - 1**. The same number of values as signed, but all non-negative, so the positive maximum is about twice as big.

> [!note] Remembering signed vs unsigned
> A number **with a sign** (`-` or `+`) can tell positive from negative, so it's **signed**. A number **without a sign** assumes everything is positive, so it's **unsigned**.

### Unsigned overflow: wrap-around

An out-of-range unsigned value is divided by (largest value + 1), and only the **remainder** is kept (**modulo wrap-around**). This is well defined, unlike signed overflow.

```mermaid
flowchart LR
    A["255 (max, 1 byte)"] -->|"+1"| B["0"]
    B -->|"-1"| A
    C["280"] -->|"280 mod 256"| D["24"]
```

| Type | Assignment | Result |
|---|---|---|
| 16-bit unsigned | `65535` | `65535` |
| | `65536` | `0` |
| | `65537` | `1` |
| | `-1` | `65535` |
| | `-2` | `65534` |

(The C++ standard says unsigned operations "never overflow", but most programmers still call it overflow.)

### Why many developers avoid unsigned types

```mermaid
flowchart TD
    A["Unsigned problems"] --> B["Easy to go below the bottom of the range (0 is close to typical values)"]
    A --> C["Mixing signed and unsigned: the signed value is converted to unsigned"]
    A --> D["Negative arguments passed to unsigned parameters silently wrap around"]
```

**1. Going below 0 is easy**

```cpp
unsigned int x{ 2 };
unsigned int y{ 3 };
std::cout << x - y;     // 4294967295, not -1
```

**2. Mixing signed and unsigned**

```cpp
unsigned int u{ 2 };
signed int s{ 3 };
std::cout << u - s;     // 4294967295 (s converted to unsigned)

signed int s2{ -1 };
unsigned int u2{ 1 };
if (s2 < u2) ...        // false! -1 becomes 4294967295
```

**3. Wrong arguments slip through**

```cpp
void doSomething(unsigned int x) { ... }
doSomething(-1);        // -1 wraps to 4294967295, with no compiler warning by default
```

> [!tip] Best practice
> **Prefer signed integers** for quantities (even ones that should never be negative) and math, and **avoid mixing signed and unsigned**. Turn on your compiler's signed/unsigned conversion warnings (lesson 0.11).

### When unsigned is still the right choice

- **Bit manipulation**
- Algorithms that need **well-defined wrap-around** (encryption, random number generation)
- Cases that are unavoidable, such as **array indexing** (later lessons)
- **Embedded or memory-limited systems**, where unsigned types are more common

Famous wrap-around bugs: the **Donkey Kong** level-22 bug. The Civilization "nuclear Gandhi" story turned out not to be a real overflow.

---
## Fixed-width integers and `size_t` 

### The problem: sizes aren't fixed

`int` is only guaranteed to be **16 bits** but is usually **32 bits**. Code that assumes 32 bits can overflow elsewhere, and assuming 16 bits wastes memory.

```cpp
int x { 32767 };
x = x + 1;           // 32768: fine with 32-bit int, overflow with 16-bit int
```

The size was left open in early C so the compiler could pick whatever performed best on that machine.

### Fixed-width integers (C++11, `<cstdint>`)

They are **the same size on every architecture**.

| Type | Size | Range |
|---|---|---|
| `std::int8_t` / `std::uint8_t` | 1 byte | -128 to 127 / 0 to 255 |
| `std::int16_t` / `std::uint16_t` | 2 bytes | -32,768 to 32,767 / 0 to 65,535 |
| `std::int32_t` / `std::uint32_t` | 4 bytes | about ±2.1 billion / 0 to 4,294,967,295 |
| `std::int64_t` / `std::uint64_t` | 8 bytes | about ±9.2 × 10^18 / 0 to about 1.8 × 10^19 |

```cpp
#include <cstdint>
std::int32_t x { 32767 };   // always 32 bits
```

> [!warning] 8-bit types act like `char`
> `std::int8_t` and `std::uint8_t` are usually aliases for `signed char` / `unsigned char`, so `std::cout << x` often prints a **character** instead of a number (e.g. `65` prints `A`). Lesson 4.12 explains the fix. The 16-bit and larger types aren't affected.

### Downsides of fixed-width types

- **Not guaranteed to exist** on every architecture (a compile error on exotic platforms, which is unlikely today)
- May be **slower** than a wider type on some CPUs, though memory use often matters more than CPU speed

### Fast and least types (optional)

| Type | Meaning |
|---|---|
| `std::int_fast#_t` | **Fastest** type with **at least** # bits |
| `std::int_least#_t` | **Smallest** type with **at least** # bits |

Their size is implementation-defined, so behavior can differ across systems (e.g. unsigned wrap-around results differ if `uint_fast16_t` is 16, 32 or 64 bits). That defeats the point of fixed-width types.

> [!tip] Best practice
> **Avoid the fast and least types.**

### Best practices for integer types

```mermaid
flowchart TD
    A{"What do you need?"} -->|"Size doesn't matter (age, counting 1 to 10)"| B["Use int"]
    A -->|"A quantity with a guaranteed range"| C["Use std::int#_t"]
    A -->|"Bit manipulation or defined wrap-around"| D["Use std::uint#_t"]
```

**Prefer**

| Use | When |
|---|---|
| `int` | The size doesn't matter (the value fits in 16 bits). This covers most cases. |
| `std::int#_t` | You need a **guaranteed range** |
| `std::uint#_t` | Bit manipulation, or well-defined wrap-around (cryptography, random numbers) |

**Avoid**

- `short` and `long` (use a fixed-width type)
- The fast and least types
- Unsigned types for quantities (use signed)
- The 8-bit fixed-width types (prefer 16-bit)
- Compiler-specific types such as Visual Studio's `__int8`, `__int16`

The rule behind this: "better to be **correct** than fast, and to **fail at compile time** than at runtime".

### `std::size_t`

`sizeof` returns a value of type **`std::size_t`**.

| Fact | Detail |
|---|---|
| **What it is** | An **implementation-defined unsigned** integer type, used by the standard library for **sizes and lengths** |
| **Size** | At least 16 bits, usually matching the application's address width (32-bit app: 32 bits, 64-bit app: 64 bits) |
| **Header** | Include `<cstddef>` if you use it by name. `sizeof` itself needs no header. |
| **Object size limit** | No object can be larger than the biggest value `std::size_t` can hold (larger objects fail to compile). In practice the limit is lower. |

```cpp
#include <cstddef>
int x { 5 };
std::size_t s { sizeof(x) };
```

---
## Introduction to scientific notation (lesson 4.7)

**Scientific notation** is shorthand for writing very large or very small numbers. It also helps explain how floating point numbers work and where their limits are.

**Form:** `significand x 10^exponent`. By convention there is **one digit before the decimal point**.

| Decimal | Scientific | In C++ |
|---|---|---|
| 12,000 | 1.2 x 10^4 | `1.2e4` |
| Mass of Earth, 5972200000000000000000000 kg | 5.9722 x 10^24 | `5.9722e24` |
| 0.05 | 5 x 10^-2 | `5e-2` |
| Mass of an electron | 9.1093837 x 10^-31 | `9.1093837e-31` |

In C++, the letter **`e`** (or `E`) stands for "times 10 to the power of". Negative exponents are for numbers smaller than 1.

### Significant digits

The digits in the **significand** are the **significant digits**. **More digits means more precision.**

| Number | Scientific | Significant digits |
|---|---|---|
| 3.14 | `3.14e0` | 3 |
| 3.14159 | `3.14159e0` | 6 |

### Converting decimal to scientific notation

```mermaid
flowchart TD
    A["Start with exponent 0"] --> B["If no decimal point, imagine it at the right end (123 becomes 123.)"]
    B --> C["Slide the decimal point until ONE non-zero digit is left of it"]
    C --> D["Each place LEFT: exponent +1. Each place RIGHT: exponent -1."]
    D --> E["Trim leading zeros"]
    E --> F{"Did the original number have a decimal point?"}
    F -->|"No"| G["Trim trailing zeros (assumed not significant)"]
    F -->|"Yes"| H["Keep trailing zeros (they are significant)"]
```

| Start | Result | Significant digits |
|---|---|---|
| `600.410` | `6.00410e2` | 6 |
| `0.0078900` | `7.8900e-3` | 5 |
| `42030` (trailing zero not significant) | `4.203e4` | 4 |
| `42030` (trailing zero significant) | `4.2030e4` | 5 |

### Trailing zeros

- After a decimal point, trailing zeros **are significant**: `87.0` is `8.70e1` and `87.000` is `8.7000e1`. The second weighing is far more precise.
- With **no decimal point**, they're assumed **not** significant: `2100` is `2.1e3`.
- If you **know** they're significant: `2100` is `2.100e3`. A trailing point (`2100.`) also signals this.
- Both `87.0` and `87.000` are stored as just `87`, so you can't recover which one was typed.

### Quiz answers

| Number | Scientific | Significant digits |
|---|---|---|
| 34.50 | `3.450e1` | 4 |
| 0.004000 | `4.000e-3` | 4 |
| 123.005 | `1.23005e2` | 6 |
| 146000 | `1.46e5` | 3 |
| 146000.001 | `1.46000001e5` | 9 |
| 0.0000000008 | `8e-10` | 1 |
| 34500.0 | `3.45000e4` | 6 |
| 146000 (zeros significant) | `1.46000e5` | 6 |

---

## Floating point numbers (lesson 4.8)

A **floating point** type holds numbers with a **fractional part** (`4320.0`, `-3.33`, `0.01226`). The decimal point "floats", so there can be a variable number of digits on either side. Floating point types are always **signed**.

> [!tip]
> Use a decimal **point**, even if your locale uses a decimal comma.

### The three types

| Type | Typical size | Notes |
|---|---|---|
| `float` | 4 bytes | Single precision |
| `double` | 8 bytes | Double precision |
| `long double` | 8, 12 or 16 bytes | Size and format vary by platform, so **avoid** it |

The sizes aren't defined by C++, but modern machines use **IEEE 754** formats. You can check with `std::numeric_limits<double>::is_iec559`.

### Literals

```cpp
double b { 5.0 };   // no suffix: double (the default)
float  c { 5.0f };  // f suffix: float
double e { 0.0 };   // always include a decimal point
```

> [!tip] Best practice
> Make literals **match the type** of the variable they initialize, to avoid unnecessary conversions and precision loss.

### Printing

| Code | Output | Why |
|---|---|---|
| `std::cout << 5.0` | `5` | A zero fractional part isn't printed |
| `std::cout << 6.7f` | `6.7` | |
| `std::cout << 9876543.21` | `9.87654e+06` | More than 6 digits, so scientific notation is used |

### Range and precision

| Format | Range | Precision (significant digits) |
|---|---|---|
| `float` (4 bytes) | about ±1.18e-38 to ±3.4e38 | 6 to 9 (typically **7**) |
| `double` (8 bytes) | about ±2.23e-308 to ±1.80e308 | 15 to 18 (typically **16**) |
| x87 80-bit | about ±3.36e-4932 to ±1.18e4932 | 18 to 21 |
| Quadruple (16 bytes) | same range as above | 33 to 36 |

**Precision** is how many significant digits a type can store **without losing information**. A `float` represents **any number with up to 6 significant digits** exactly. More digits than the minimum may be stored inexactly.

### Output precision

`std::cout` shows only **6 significant digits** by default. Change it with `std::setprecision` (from `<iomanip>`).

```cpp
std::cout << std::setprecision(17);
std::cout << 3.33333333333333333333f;   // 3.3333332538604736 (float: error appears sooner)
std::cout << 3.33333333333333333333;    // 3.3333333333333335 (double)
```

> [!note]
> Manipulators are **sticky** (they stay set), except `std::setw`. Showing 17 digits doesn't make the value that precise.

### Rounding errors

When a number can't be stored exactly, you get a **rounding error**.

```cpp
float f { 123456789.0f };           // 10 significant digits, float keeps about 7
std::cout << std::setprecision(9) << f;   // 123456792
```

**Why `0.1` is inexact:** in binary, `0.1` is the infinite sequence `0.000110011...`, so it must be cut off.

```cpp
double d{ 0.1 };
std::cout << std::setprecision(17) << d;   // 0.10000000000000001
```

```cpp
double d2{ 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 + 0.1 };
// prints 0.99999999999999989, NOT 1
```

```mermaid
flowchart LR
    A["Number can't be stored exactly"] --> B["Rounding error"]
    B --> C["Math operations make it grow"]
    C --> D["Comparing floats with == can give wrong results (lesson 6.7)"]
```

> [!note] Key insight
> Rounding errors are **the norm, not the exception**. Never assume floating point values are exact, and be wary of using them for **money**.

> [!tip] Best practice
> **Favor `double` over `float`** unless space is tight, because a `float`'s limited precision often causes inaccuracies.

### Special values (IEEE 754)

| Value | Meaning | Example |
|---|---|---|
| **Inf** | Infinity (signed: `+inf`, `-inf`) | `5.0 / 0.0` gives `inf` |
| **NaN** | "Not a Number" | `0.0 / 0.0` gives `nan` |
| **Signed zero** | Separate `+0.0` and `-0.0` | `-0.0 / posinf` gives `-0` |

Printed results vary by platform (e.g. Visual Studio prints `-nan(ind)`).

> [!tip] Best practice
> Avoid dividing by `0.0`, even if your compiler allows it.

### Summary

- Floating point types hold **very large or small numbers**, including fractions.
- They have **small rounding errors**, and math operations make them grow.
- Comparisons may not behave as expected.

---

## Boolean values (lesson 4.9)

A **Boolean** (`bool`) has only two values: **`true`** and **`false`**. (Named after George Boole, so it's capitalized in English.)

```cpp
bool b1 { true };
bool b2 { false };
b1 = false;
bool b3 {};        // default-initialized to false
bool b4 { !true }; // logical NOT: b4 is false
```

The **logical NOT operator `!`** flips `true` and `false`.

### How bools are stored

`true` is stored as the integer **`1`**, and `false` as **`0`**. So `bool` is an **integral type**.

### Printing

```cpp
std::cout << true;               // 1
std::cout << std::boolalpha;     // print bools as words
std::cout << true;               // true
std::cout << std::noboolalpha;   // back to 1 and 0
```

### Integer to bool conversion

| Context | `0` | `1` | `2` or other |
|---|---|---|---|
| **Brace initialization** `bool b { 2 };` | `false` (OK) | `true` (OK) | **Compile error** (narrowing) |
| **Implicit conversion** `bool b = 4;` | `false` | `true` | `true` |

You should really use `true` and `false` instead of `0` and `1`.

### Inputting bools

By default, `std::cin` accepts **only `0` and `1`**.

```mermaid
flowchart TD
    A["User types a value for a bool"] --> B{"std::boolalpha enabled for cin?"}
    B -->|"No (default)"| C["0 is false, 1 is true. Typing 'true' fails silently and gives false."]
    B -->|"Yes"| D["Accepts only lowercase 'true' and 'false'. 0 and 1 now fail."]
```

```cpp
std::cin >> std::boolalpha;    // accept the words true and false
std::cin >> b;
std::cout << std::boolalpha;   // print as words (independent control)
```

> [!warning]
> With `boolalpha` on for input, `True` and `TRUE` are rejected, and so are `0` and `1`. `cin` and `cout` have **independent** `boolalpha` settings. Failed input puts `cin` in failure mode (lesson 9.5).

### Bool return values

Functions that check something return `bool`, and are usually named starting with **`is`** or **`has`**.

```cpp
// returns true if x and y are equal, false otherwise
bool isEqual(int x, int y)
{
    return x == y;      // == produces true or false
}
```

> [!note]
> Booleans are a huge part of C++. You'll use them more than all the other fundamental types combined.

---

## Summary

| Topic                   | Remember                                                                              |
| ----------------------- | ------------------------------------------------------------------------------------- |
| **Scientific notation** | `significand e exponent`, e.g. `1.2e4`. More significand digits means more precision. |
| **Trailing zeros**      | Significant after a decimal point, assumed not significant without one                |
| **float / double**      | 4 / 8 bytes, typically about 7 / 16 significant digits. Prefer `double`.              |
| **Literals**            | `5.0` is a `double`, `5.0f` is a `float`. Always include the decimal point.           |
| **Rounding errors**     | Normal, and they grow with math operations. Don't trust `==` on floats.               |
| **Special values**      | `inf`, `nan`, `-0`. Avoid dividing by `0.0`.                                          |
| **bool**                | `true` (1) or `false` (0), an integral type                                           |
| **Printing / input**    | `std::boolalpha` for words (separate controls for `cin` and `cout`)                   |

---
## Introduction to if statements (lesson 4.10)

A **conditional statement** runs code **only if a condition is true**. The simplest is the **if statement**. A **condition** is an expression that evaluates to a Boolean.

```cpp
if (condition)
    true_statement;
```

```mermaid
flowchart TD
    A["Evaluate the condition"] --> B{"true or false?"}
    B -->|"true"| C["Run true_statement"]
    B -->|"false"| D["Skip it"]
    C --> E["Continue after the if"]
    D --> E
```

> [!warning]
> An `if` runs **only one statement**. Running several needs a block `{ }` (lesson 8.2).

```cpp
if (x == 0)
    std::cout << "The value is zero\n";
```

`==` tests whether two values are equal and returns `true` or `false`.

> [!warning] `=` vs `==`
> `if (x = 0)` **assigns** 0 to `x` (and the condition is then false). You almost always mean `==`.

### if-else

`else` runs when the condition is **false**. It's simpler than two separate `if`s.

```cpp
if (x == 0)
    std::cout << "The value is zero\n";
else
    std::cout << "The value is non-zero\n";
```

### Chaining

```cpp
if (x > 0)
    std::cout << "The value is positive\n";
else if (x < 0)
    std::cout << "The value is negative\n";
else
    std::cout << "The value is zero\n";
```

```mermaid
flowchart TD
    A{"x greater than 0?"} -->|"yes"| B["positive"]
    A -->|"no"| C{"x less than 0?"}
    C -->|"yes"| D["negative"]
    C -->|"no"| E["zero"]
```

You can chain **as many conditions as you need**. `<` and `>` return Booleans too.

### Boolean functions as conditions

A condition can be a **function call** that returns `bool`:

```cpp
if (isEqual(x, y))
    std::cout << x << " and " << y << " are equal\n";
else
    std::cout << x << " and " << y << " are not equal\n";
```

### Non-Boolean conditions

A non-Boolean condition is **converted** to `bool`: **non-zero is `true`, zero is `false`**.

```cpp
int x { 4 };
if (x)                 // true, because 4 is non-zero
    std::cout << "hi\n";
```

> [!note] Key insight
> `if (x)` means "if `x` is non-zero (or non-empty)".

### Early returns

A `return` that is **not the last statement** in a function is an **early return**. It makes the function return immediately.

```cpp
int abs(int x)
{
    if (x < 0)
        return -x;     // early return, only when x < 0
    return x;
}
```

- An **unconditional** early return is pointless, because the code after it never runs.
- Combined with `if`, early returns **conditionalize the return value** or abort a function on an error.
- They used to be frowned upon, but are widely accepted now (see lesson 8.11).


```cpp
bool isPrime(int x)
{
    if (x == 2) return true;
    if (x == 3) return true;
    if (x == 5) return true;
    if (x == 7) return true;
    return false;
}

int main()
{
    std::cout << "Enter a number 0 through 9: ";
    int x{};
    std::cin >> x;

    if (isPrime(x))
        std::cout << "The digit is prime\n";
    else
        std::cout << "The digit is not prime\n";
}
```

---

## Chars (lesson 4.11)

A **`char`** holds **a single character** (a letter, digit, symbol or whitespace). It's an **integral type**: the value is stored as an **integer** and interpreted as an **ASCII** character.

```mermaid
flowchart LR
    A["'a' in your code"] -->|"stored as"| B["integer 97"]
    B -->|"cout interprets it as a char"| A
```

**ASCII** maps the numbers **0 to 127** to English characters (e.g. `97` is `'a'`, `65` is `'A'`, `48` is `'0'`, `32` is a space).

| Codes | Kind |
|---|---|
| **0 to 31 and 127** | **Unprintable** control characters, mostly obsolete |
| **32 to 126** | **Printable** letters, digits and punctuation |

### Initializing

```cpp
char ch1{ 'a' };   // preferred
char ch2{ 97 };    // same value, but not preferred
```

> [!warning] A digit character is not a number
> `char ch{ 5 }` stores the integer **5**. `char ch{ '5' }` stores the **code point for the character** `'5'`, which is **53**.

### Printing and inputting

- `std::cout << ch` prints the **character**.
- `std::cin >> ch` extracts **one character**. The rest of the input stays in the buffer for the next extraction.

```cpp
// user types: abcd
std::cin >> ch;   // ch = 'a', "bcd" left in the buffer
std::cin >> ch;   // ch = 'b' (does not wait: input was already queued)
```

- `>>` **skips leading whitespace**, so it can't read a space.
- To read whitespace characters, use **`std::cin.get(ch)`**, which doesn't skip them.

For more than one character, use a **string** (lesson 5.7).

### Size and sign

- A `char` is always **1 byte**.
- It can be **signed or unsigned** by default (usually signed). For ASCII it doesn't matter.
- If you use a `char` for small integers (avoid unless optimizing), **state the sign**: `signed char` is -128 to 127, and `unsigned char` is 0 to 255.

### Escape sequences

Start with a **backslash** (`\`).

| Sequence | Meaning |
|---|---|
| `\n` | Newline |
| `\t` | Horizontal tab |
| `\'` | Single quote |
| `\"` | Double quote |
| `\\` | Backslash |
| `\a` | Alert (beep) |
| `\b` | Backspace |
| `\r` | Carriage return |
| `\xNN` | Character with that hex code (e.g. `\x6F` is `o`) |

> [!warning]
> The slash is a **backslash** `\`, not a forward slash `/`.

### Single vs double quotes

```mermaid
flowchart TD
    A["Quotes in C++"] --> B["'a'  single quotes"]
    A --> C["&quot;abc&quot;  double quotes"]
    B --> B1["A char literal: ONE character"]
    C --> C1["A C-style string literal: zero or more characters"]
```

> [!tip] Best practice
> Single characters usually get **single quotes** (`'t'`, `'\n'`). For output, double-quoting everything (`"\n"`) is an acceptable exception for consistency.

### Avoid multicharacter literals

`'56'`, `'/n'` and `'!\n'` are **multicharacter literals**. Their value is **implementation-defined**, and `cout` prints it as a **number**.

| Code | What you wanted | What printed |
|---|---|---|
| `std::cout << add(1, 2) << '/n';` | `3` then a newline | `312142` |
| `std::cout << x << '!\n';` | `5!` then a newline | `58458` |

> [!tip] Best practice
> Avoid multicharacter literals. Double quotes (`"!\n"`) would avoid the problem here.

### Other char types

| Type | Use |
|---|---|
| `char8_t` (C++20), `char16_t`, `char32_t` | Unicode (UTF-8, UTF-16, UTF-32) |
| `wchar_t` | **Avoid**, except for the Windows API, because its size varies |

Unicode has over 144,000 code points. For now, **stick to ASCII**, because other characters may display incorrectly.

---

## Type conversion and `static_cast` (lesson 4.12)

**Type conversion** turns a value of one type into another type.

### Implicit conversion

The compiler converts **automatically** when types don't match.

```cpp
void print(double x) { std::cout << x; }

print(5);        // int 5 is converted to double 5.0, prints 5
```

> [!note] Key insight
> A conversion **produces a new value** (in a temporary object). The **original variable is not changed**. It behaves like a function that takes the value and returns the converted one.

### Unsafe conversions

Some conversions can **lose data** (e.g. `double` to `int` drops the fraction). The compiler usually **warns**.

```cpp
void print(int x) { std::cout << x; }
print(5.5);      // warning, prints 5 (fraction dropped)
```

```mermaid
flowchart LR
    A["char to int"] --> B["Always preserves the value (safe)"]
    C["double to int"] --> D["May change the value (unsafe, warning)"]
```

**Brace initialization** turns unsafe conversions into **errors**, which is one reason to prefer it:

```cpp
double d { 5 };     // OK: int to double is safe
int x { 5.5 };      // ERROR: double to int is not safe
```

### Explicit conversion: `static_cast`

Tells the compiler "I want this conversion, and I take responsibility". **No warning** is given.

```cpp
static_cast<new_type>(expression)
```

```cpp
print( static_cast<int>(5.5) );   // explicit double to int: prints 5, no warning
```

> [!note]
> Whenever you see angle brackets `<>` in C++ code, the thing between them is usually a **type**.

**Printing a `char` as its number:**

```cpp
char ch{ 97 };
std::cout << ch << " has value " << static_cast<int>(ch);   // a has value 97
```

`ch` itself is still a `char`. Only its **value** was converted.

### Sign conversions

| Value fits in the destination type? | Result |
|---|---|
| **Yes** | Value unchanged, only the type changes |
| **No, destination unsigned** | **Modulo wrap-around** (`-1` becomes `4294967295`) |
| **No, destination signed** | **Implementation-defined before C++20**, modulo wrap from C++20 (`4294967295` becomes `-1`) |

### `std::int8_t` and `std::uint8_t` act like `char`

```cpp
std::int8_t myInt{ 65 };
std::cout << myInt;                     // prints 'A' on most systems, not 65
std::cout << static_cast<int>(myInt);   // always prints 65
```

**Input** has the same problem: typing `35` reads the character `'3'` (code **51**), so the value stored is `51`. The 16-bit and larger fixed-width types always behave as integers.

### Quiz answers

**1. Print a character and its ASCII code:**

```cpp
#include <iostream>

int main()
{
    std::cout << "Enter a single character: ";
    char ch{};
    std::cin >> ch;
    std::cout << "You entered '" << ch << "', which has ASCII code "
              << static_cast<int>(ch) << ".\n";
    return 0;
}
```

**2. Using implicit conversion instead** (prefer explicit in real code):

| Way | Example |
|---|---|
| Initialize an `int` with the `char` | `int i{ ch };` then print `i` |
| Pass it to a function with an `int` parameter | `void print(int x)`, then `print(ch)` |
| Return it from a function that returns `int` | `int toInt(char c) { return c; }` |
| Use it in arithmetic | `ch + 0` or `ch * 1` |

---

## Summary

| Topic | Remember |
|---|---|
| **`if`** | Runs one statement when the condition is `true`. Use `else` for the other case and `else if` to chain. |
| **Non-Boolean condition** | Zero is `false`, anything else is `true` |
| **Early return** | A `return` that isn't last, often guarded by an `if` |
| **`char`** | One character, stored as an ASCII integer. `'a'` is 97. |
| **Quotes** | `'c'` is one char, `"text"` is a string |
| **`cin >> char`** | Reads one character and skips leading whitespace. Use `cin.get(ch)` to read whitespace. |
| **Escape sequences** | Backslash. `'/n'` is a bug, `'\n'` is correct. |
| **Multicharacter literals** | Avoid (`'56'`, `'!\n'`) |
| **Implicit conversion** | Automatic, may warn if it loses data |
| **`static_cast<T>(x)`** | Explicit conversion, no warning |
| **`int8_t` / `uint8_t`** | Usually print like `char`, so cast to `int` |

---
