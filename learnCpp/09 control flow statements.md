## Control flow categories (lesson 8.1)

| Category | Meaning | C++ keywords |
|---|---|---|
| **Conditional statements** | Run code **only if** a condition is met | `if`, `else`, `switch` |
| **Jumps** | Tell the CPU to **start executing at another location** | `goto`, `break`, `continue` |
| **Function calls** | **Jump to another location and come back** | function calls, `return` |
| **Loops** | **Repeat** code zero or more times until a condition is met | `while`, `do-while`, `for`, ranged-`for` |
| **Halts** | **Terminate** the program | `std::exit()`, `std::abort()` |
| **Exceptions** | A special flow structure for **error handling** | `try`, `throw`, `catch` |

```cpp
if (condition)
    true_statement;

// or
if (condition)
    true_statement;
else
    false_statement;    
```
#### Null statement

A **null statement** is an expression statement that consists of just a semicolon:
```cpp
if (x > 10)
    ; // this is a null statement
```

#### constexpr usage

`if constexpr` is **to make the compiler choose which code to compile based on a condition known at compile time.**
Unlike a normal `if`, the unused branch is discarded during compilation.

```cpp
#include <iostream>

int main()
{
	constexpr double gravity{ 9.8 };

	if constexpr (gravity == 9.8) // now using constexpr if
		std::cout << "Gravity is normal.\n";
	else
		std::cout << "We are not on Earth.\n";

	return 0;
}
```

### Switch statement


```cpp
switch (expression)
{
case constant1:
    // statements
    break;
case constant2:
    // statements
    break;
default:
    // statements
    break;
}
```
### Rules

| Rule | Detail |
|---|---|
| **Expression type** | Must be **integral or enum** (`int`, `char`, `bool`, `enum`). **Not** `double` and **not** strings. |
| **Case labels** | Must be **constant expressions** of a matching type, and **unique** |
| **`default`** | Optional, runs when nothing matches. Conventionally placed **last**. |

---

### 1. Basic form with `break`

```cpp
switch (choice)
{
case 1:
    std::cout << "One\n";
    break;
case 2:
    std::cout << "Two\n";
    break;
default:
    std::cout << "Something else\n";
    break;
}
```

### 2. Multiple statements per case

You don't need braces around several statements in a case:

```cpp
case 1:
    std::cout << "Starting\n";
    ++count;
    break;
```

### 3. Grouping cases (several labels, one action)

```cpp
switch (ch)
{
case 'a':
case 'e':
case 'i':
case 'o':
case 'u':
    std::cout << "vowel\n";
    break;
default:
    std::cout << "not a vowel\n";
    break;
}
```

### 4. Intentional fallthrough

Without `break`, execution **continues into the next case**.

```cpp
switch (level)
{
case 3:
    std::cout << "Unlock gold\n";
    [[fallthrough]];          // C++17: tells the compiler (and readers) this is deliberate
case 2:
    std::cout << "Unlock silver\n";
    [[fallthrough]];
case 1:
    std::cout << "Unlock bronze\n";
    break;
}

// O/P if level 3 :
Unlock gold
Unlock silver
Unlock bronze
```

> [!warning]
> A **forgotten `break`** is the most common switch bug. Compilers warn with `-Wimplicit-fallthrough` (part of `-Wextra` on GCC). `[[fallthrough]];` silences the warning when it's intentional.

### 5. `return` instead of `break`

Inside a function, `return` also leaves the switch:

```cpp
std::string_view getColorName(Color c)
{
    switch (c)
    {
    case red:   return "red";
    case green: return "green";
    case blue:  return "blue";
    }
    return "unknown";
}
```

### 6. Switching on an `enum`

```cpp
enum Color { red, green, blue };

switch (color)
{
case red:   /* ... */ break;
case green: /* ... */ break;
case blue:  /* ... */ break;
}
```

Leaving out `default` for a fully covered enum lets the compiler warn you when you **add a new enumerator and forget to handle it**.

### 7. Declaring variables inside cases


```cpp
switch (x)
{
case 1:
{                       // braces create their own scope
    int y{ 5 };
    std::cout << y;
    break;
}
case 2:
    break;
}
```

You can also define variables **before the first case** (they're visible in all cases).

### 8. Init-statement (C++17)

```cpp
switch (int n{ getValue() }; n)
{
case 1: /* ... */ break;
default: break;
}
```

---
### Goto statement

```cpp
#include <iostream>

void printCats(bool skip)
{
    if (skip)
        goto end; // jump forward; statement label 'end' is visible here due to it having function scope

    std::cout << "cats\n";
end:
    ; // statement labels must be associated with a statement
}

int main()
{
    printCats(true);  // jumps over the print statement and doesn't print anything
    printCats(false); // prints "cats"

    return 0;
}
```

```cpp
#include <iostream>
#include <cmath> // for sqrt() function

int main()
{
    double x{};
tryAgain: // this is a statement label
    std::cout << "Enter a non-negative number: ";
    std::cin >> x;

    if (x < 0.0)
        goto tryAgain; // this is the goto statement

    std::cout << "The square root of " << x << " is " << std::sqrt(x) << '\n';
    return 0;
}
```

```cpp
int main()
{
    goto skip;   // error: this jump is illegal because...
    int x { 5 }; // this initialized variable is still in scope at statement label 'skip'
skip:
    x += 3;      // what would this even evaluate to if x wasn't initialized?
    return 0;
}
```

---
### While loop

```cpp
while (condition)
{
    // Code executes while condition is true
}
```

#### Do - While loop

```cpp
do
    statement; // can be a single statement or a compound statement
while (condition);
```

#### For Loop

```cpp
for (init-statement; condition; end-expression)
   statement;
```

```cpp
#include <iostream>

int main()
{
    // oops, we used operator< instead of operator<=
    for (int i{ 1 }; i < 5; ++i)
    {
        std::cout << i << ' ';
    }

    std::cout << '\n';

    return 0;
}
```
##### Omitted expr
```cpp
#include <iostream>

int main()
{
    int i{ 0 };
    for ( ; i < 10; ) // no init-statement or end-expression
    {
        std::cout << i << ' ';
        ++i;
    }

    std::cout << '\n';

    return 0;
}
```

----
## Halts: 

A **halt** is a flow control statement that **terminates the program**. In C++ halts are **functions**, not keywords.

### What happens when `main()` returns

```mermaid
flowchart LR
    A["main() returns"] --> B["Local variables and parameters destroyed"]
    B --> C["std::exit(status code) called implicitly"]
    C --> D["Static objects destroyed, file cleanup"]
    D --> E["Control returns to the OS"]
```

### `std::exit()`

Terminates the program **normally**. *Normal* means it exits in an expected way, and says nothing about success (that's what the **status code** is for).

```cpp
#include <cstdlib>   // for std::exit

std::exit(0);        // can be called from ANY function
// statements after this never run
```

> [!warning]
> `std::exit()` doesn't destroy local variables. That's dangerous if your program relies on them cleaning themselves up.

### Without std::atexit()

```cpp
void cleanup()
{
    std::cout << "Cleaning up...\n";
}

int main()
{
    std::cout << "Program started\n";

    cleanup();  // We manually call cleanup

    return 0;
}
```
### `std::atexit()`

Registers a function to run **automatically when the program exits through `std::exit()`**, so you don't have to remember cleanup before every exit call.

```cpp
#include <iostream>
#include <cstdlib>

void cleanup()
{
    std::cout << "Cleaning up...\n";
}

int main()
{
    std::atexit(cleanup);  // Register cleanup function

    std::cout << "Program started\n";

    return 0;
}
```

```cpp
void cleanup() { std::cout << "cleanup!\n"; }

int main()
{
    std::atexit(cleanup);   // pass the NAME, not cleanup() (that would call it now)
    std::cout << 1 << '\n';
    std::exit(0);           // prints "cleanup!" automatically
}
```

| Rule | Detail |
|---|---|
| **Registered function** | Takes **no parameters** and returns **nothing** |
| **Registered functions** | Also run if the program exits by `main()` **returning** |
| **Multiple functions** | Allowed, called in **reverse order** of registration (last registered runs first) |
| **Register once** | Usually from `main()` |

**Why bother cleaning up?** Modern OSes reclaim memory anyway, but cleanup builds good habits, keeps memory profilers accurate, and covers things like **flushing data to a file** or **notifying a server** before shutdown.

> [!note] Advanced
> In **multi-threaded** programs `std::exit()` can crash the program (static objects may still be in use). `std::quick_exit()` and `std::at_quick_exit()` terminate normally **without** cleaning up static objects.

### `std::abort()` and `std::terminate()`

| Function | Meaning |
|---|---|
| **`std::abort()`** | **Abnormal** termination (an unusual runtime error the program can't recover from). **No cleanup at all.** Called implicitly by some failures (e.g. `assert`, lesson 9.6). |
| **`std::terminate()`** | Mostly called **implicitly when an exception isn't handled**. By default it calls `std::abort()`. |

### Comparison

| | `return` from `main` | `std::exit()` | `std::abort()` |
|---|---|---|---|
| **Termination** | Normal | Normal | **Abnormal** |
| **Locals destroyed** | Yes | **No** | **No** |
| **Static objects destroyed** | Yes | Yes | **No** |
| **`atexit` functions run** | Yes | Yes | **No** |

### When should you use a halt?

**Almost never.** Destroying local objects is a core part of C++, and none of these functions do it.

> [!tip] Best practice
> Use a halt only if there's **no safe or reasonable way to return normally** from `main()`. If exceptions aren't disabled, **prefer exceptions** for error handling.

Programs can also shut down unexpectedly (a crash, the user killing the app, power loss), so a well-designed program should **tolerate being stopped at any point** with minimal harm. For example, games **autosave** periodically.

---

## Introduction to random number generation 

Random numbers matter in **games**, **statistical models** and **cryptography**. But computers are built to be **predictable** (2 + 2 must always be 4), so they can't produce truly random numbers in software. They **simulate** randomness with an **algorithm**.


```cpp
int plusOne()
{
    static int s_state { 3 };   // initialized once
    ++s_state;                  // 1. modify the state
    return s_state;             // 2. generate the output from the new state
}
// prints 4, 5, 6
```

### Pseudo-random number generators (PRNGs)

A **PRNG** is an algorithm that generates a sequence of numbers whose properties **simulate** randomness. It works like `plusOne()`: each call **modifies the state** (with math), then **generates a number from the new state**.

```mermaid
flowchart LR
    A["Seed"] --> B["Initial state"]
    B --> C["Modify the state"]
    C --> D["Generate a number from the new state"]
    D --> C
```

```cpp
#include <iostream>

// For illustrative purposes only, don't use this
unsigned int LCG16() // our PRNG
{
    static unsigned int s_state{ 0 }; // only initialized the first time this function is called

    // Generate the next number

    // We modify the state using large constants and intentional overflow to make it hard
    // for someone to casually determine what the next number in the sequence will be.

    s_state = 8253729 * s_state + 2396403; // first we modify the state
    return s_state % 32768; // then we use the new state to generate the next number in the sequence
}

int main()
{
    // Print 100 random numbers
    for (int count{ 1 }; count <= 100; ++count)
    {
        std::cout << LCG16() << '\t';

        // If we've printed 10 numbers, start a new row
        if (count % 10 == 0)
            std::cout << '\n';
    }

    return 0;
}
```

That example alternates even and odd, which is not very random. Real PRNGs use **more state** and **more complex math**.

### Seeding

A PRNG is **deterministic**: the same starting state always produces the **same sequence**. A **seed** is the value (or values) used to set the PRNG's **initial state**. A PRNG that has been given one is **seeded**.

| Seed | Output |
|---|---|
| `7` | `10458 3853 16032 ...` (the same every run) |
| `7` again | **identical** sequence |
| `9876` | a **different** sequence |

> [!note] Key insight
> Every value a PRNG produces is **deterministically calculated from the seed**.

To get different numbers each run, the seed must vary. You can't use a PRNG to make its own seed, so a separate **seed generation** algorithm is used (next lesson).

### Seed quality and underseeding

- A PRNG with **n bits of state** can produce up to **2^n** different sequences.
- In practice it's limited by **how many different seeds** you can supply. If your seeding method only gives 4 values, you get at most 4 sequences.
- A PRNG without enough quality seed bits is **underseeded**. Possible symptoms:
  - Consecutive runs are **correlated**
  - Some values can **never** be generated (e.g. an underseeded Mersenne Twister might never produce 7 or 13 first)
  - Someone can **guess the seed** from the first outputs and predict everything after

> [!note] Advanced
> An ideal seed has **at least as many bits as the PRNG's state**, **independently random** bits, a good mix of 0s and 1s, **no stuck bits** (the system clock has some), and low correlation with earlier seeds. Seeding with a **single 32-bit or 64-bit value** usually leaves a PRNG underseeded.

### What makes a good PRNG (optional)

| Property | Meaning |
|---|---|
| **Distribution uniformity** | Every number is generated with about the **same probability**. A **histogram** (count per value) shows bias. A biased PRNG might give players too many rare drops. |
| **Unpredictability** | You can't guess the next number. `return ++num` is perfectly uniform but fully predictable. Even `LCG16()` can be cracked from a few outputs, which would let betting-site customers always win. |
| **Good dimensional distribution** | Low, middle, high, odd and even numbers appear **seemingly at random** (not all lows, then all highs) |
| **High period for all seeds** | The **period** is how long before the sequence **repeats**. A short-period seed (e.g. repeating every 14 numbers) is bad. |
| **Efficiency** | Memory is rarely an issue (usually under 4 KB). But a **larger state** is easier to underseed and slower to seed, and mixing the state **takes time** if you need many numbers. |

### PRNGs in C++ (`<random>`)

| Type | Family | Period | State | Performance | Quality | Use it? |
|---|---|---|---|---|---|---|
| `minstd_rand`, `minstd_rand0` | Linear congruential | 2^31 | 4 bytes | Bad | Awful | **No** |
| **`mt19937`, `mt19937_64`** | **Mersenne Twister** | 2^19937 | 2500 bytes | Decent | Decent | **Probably** |
| `ranlux24`, `ranlux48` | Subtract and carry | 10^171 | 96 bytes | Awful | Good | No |
| `knuth_b` | Shuffled LCG | 2^31 | 1028 bytes | Awful | Bad | No |
| `default_random_engine` | Implementation-defined | Varies | Varies | ? | ? | No |
| `rand()` (from C) | Linear congruential | 2^31 | 4 bytes | Bad | Awful | **No** |

> [!warning]
> There's **no reason to use** `knuth_b`, `default_random_engine` or `rand()`. So if your course uses `rand()` and `srand()`, those are the outdated option.

**Mersenne Twister** is fine for most applications, but it's a bit outdated. Its output can be **predicted after seeing 624 numbers**, so it's unsuitable when **unpredictability** matters.

For the highest quality, the fastest results, or cryptography, use a **third-party library**:

| Need | Choices |
|---|---|
| **Non-cryptographic** PRNG | Xoshiro family, Wyrand (PCG is also well regarded, but it's a third-party library too) |
| **Cryptographic** (unpredictable) PRNG | ChaCha family |

### Why seeds are still useful

A fixed, **reproducible** seed is valuable for:

- **Debugging** (reproduce a bug that happens 1 run in 100)
- **Scientific simulations** (e.g. Monte Carlo): repeatable runs
- **Test cases** that are varied but reproducible
- **Game level generators** (share a seed to share the same map, like Minecraft)
- Procedural **shaders and textures** that look the same every run

If you want something **less predictable**, use a **cryptographically secure** PRNG instead.

---
## Generating random numbers using Mersenne Twister 

All randomization tools live in the **`<random>`** header.
### The Mersenne Twister

Probably the most popular PRNG in any language. It's a bit old but gives good quality and decent performance.

| Type | Generates |
|---|---|
| `std::mt19937` | **32-bit** unsigned integers |
| `std::mt19937_64` | **64-bit** unsigned integers |

```cpp
#include <iostream>
#include <random> // for std::mt19937

int main()
{
	std::mt19937 mt{}; // Instantiate a 32-bit Mersenne Twister

	// Print a bunch of random numbers
	for (int count{ 1 }; count <= 40; ++count)
	{
		std::cout << mt() << '\t'; // generate a random number

		// If we've printed 5 numbers, start a new row
		if (count % 5 == 0)
			std::cout << '\n';
	}

	return 0;
}
```

`mt()` is shorthand for calling `mt.operator()`, which returns the next result in the sequence.

### Getting numbers in a smaller range

A PRNG always produces numbers across its **full range** (0 to 4,294,967,295 for `mt19937`). To get 1 to 6 (a die) or 7 to 11 (sword damage), use a **random number distribution**, which converts PRNG output into another distribution.

The one you'll use most is the **uniform distribution**: every value between X and Y (**inclusive**) is equally likely.

```cpp
#include <iostream>
#include <random> // for std::mt19937 and std::uniform_int_distribution

int main()
{
	std::mt19937 mt{};

	// Create a reusable random number generator that generates uniform numbers between 1 and 6
	std::uniform_int_distribution die6{ 1, 6 }; // for C++14, use std::uniform_int_distribution<> die6{ 1, 6 };

	// Print a bunch of random numbers
	for (int count{ 1 }; count <= 40; ++count)
	{
		std::cout << die6(mt) << '\t'; // generate a roll of the die here

		// If we've printed 10 numbers, start a new row
		if (count % 10 == 0)
			std::cout << '\n';
	}

	return 0;
}                     // a roll between 1 and 6
```

```mermaid
flowchart LR
    A["Seed"] --> B["std::mt19937: raw 32-bit numbers"]
    B --> C["std::uniform_int_distribution: converts to the range you want"]
    C --> D["die6(mt) gives 1 to 6"]
```

> [!note]
> Doing the conversion yourself (e.g. `mt() % 6 + 1`) is tricky to make **unbiased**, which is why the distribution exists.

### The problem: the same sequence every run

`std::mt19937 mt{};` is **value-initialized**, so it always gets the **same seed**, and the program prints the same "random" numbers every run.

The seed doesn't have to be random, it just has to **change each run**. (A random seed would be a catch-22.) Two common ways:

```mermaid
flowchart TD
    A["Seed that changes every run"] --> B["System clock"]
    A --> C["std::random_device (preferred)"]
```

### Seeding with the system clock

```cpp
#include <iostream>
#include <random> // for std::mt19937
#include <chrono> // for std::chrono

int main()
{
	// Seed our Mersenne Twister using steady_clock
	std::mt19937 mt{ static_cast<std::mt19937::result_type>(
		std::chrono::steady_clock::now().time_since_epoch().count()
		) };

	// Create a reusable random number generator that generates uniform numbers between 1 and 6
	std::uniform_int_distribution die6{ 1, 6 }; // for C++14, use std::uniform_int_distribution<> die6{ 1, 6 };

	// Print a bunch of random numbers
	for (int count{ 1 }; count <= 40; ++count)
	{
		std::cout << die6(mt) << '\t'; // generate a roll of the die here

		// If we've printed 10 numbers, start a new row
		if (count % 10 == 0)
			std::cout << '\n';
	}

	return 0;
}
```

- Uses the number of clock "ticks" since the clock's epoch (a very small unit, usually nanoseconds).
- Old code often uses `std::time()`.
- **Downside:** runs started close together get **similar seeds**, which can hurt statistical quality.

| Clock | Notes |
|---|---|
| `steady_clock` | Might have coarser ticks, but users **can't adjust it** |
| `high_resolution_clock` | Finest granularity, but may use the system clock, which **can be changed or rolled back** |

### Seeding with `std::random_device`

```cpp
#include <iostream>
#include <random> // for std::mt19937 and std::random_device

int main()
{
	std::mt19937 mt{ std::random_device{}() };

	// Create a reusable random number generator that generates uniform numbers between 1 and 6
	std::uniform_int_distribution die6{ 1, 6 }; // for C++14, use std::uniform_int_distribution<> die6{ 1, 6 };

	// Print a bunch of random numbers
	for (int count{ 1 }; count <= 40; ++count)
	{
		std::cout << die6(mt) << '\t'; // generate a roll of the die here

		// If we've printed 10 numbers, start a new row
		if (count % 10 == 0)
			std::cout << '\n';
	}

	return 0;
}
```

`std::random_device` is an **implementation-defined** PRNG, which typically asks the **OS** for a random number.

> [!tip] Best practice
> **Use `std::random_device` to seed your PRNGs** (unless it's not properly implemented for your compiler or architecture).

- It isn't required to be non-deterministic. Old **MinGW** (before GCC 9.2) gave the same sequence every run. Current GCC, Clang and Visual Studio are fine.
- `std::random_device{}()` creates a **temporary** object and calls its `operator()` once.

**Why not use `random_device` as the generator itself?** It may be **expensive**, may **pause** waiting for entropy, and its pool can be **depleted**, hurting other programs. Use it to **seed** other PRNGs.

### Seed only once

> [!tip] Best practice
> **Seed a PRNG once and never reseed it.** Reseeding resets the state and can make results less random (or not random at all).

```cpp
#include <iostream>
#include <random>

int getCard()
{
    std::mt19937 mt{ std::random_device{}() }; // this gets created and seeded every time the function is called
    std::uniform_int_distribution card{ 1, 52 };
    return card(mt);
}

int main()
{
    std::cout << getCard() << '\n';

    return 0;
}
```

Create the generator **once** and reuse it (lesson 8.15 shows how to share one across functions and files).

> [!warning]
> If you pass the generator into a function, pass it **by reference**. A copy has the same state every time, so you would keep getting the same number. (Reference parameters are covered later.)

### Underseeding the Mersenne Twister

The Mersenne Twister's state is **19937 bits**: **624 32-bit integers**. A **single** integer seed is badly **underseeded**. For example, seeding `mt19937` with one 32-bit value **can never produce 42 as its first result**.

**`std::seed_seq`** helps. Give it as many random values as you have, and it **generates additional, well-mixed seed values** to fill the state. It doesn't add true randomness, but gives a better mix of 0 and 1 bits.

```cpp
std::random_device rd{};
std::seed_seq ss{ rd(), rd(), rd(), rd(), rd(), rd(), rd(), rd() };   // 8 values
std::mt19937 mt{ ss };
```

| Question | Answer |
|---|---|
| **Why not give it 624 values?** | That's likely **slow** and may **drain** `random_device`'s pool |
| **Other seed ingredients?** | The clock, thread id, process id, function addresses and so on (you can add a clock value to the `seed_seq`) |
| **Alternative** | Use a PRNG with a **smaller state** (64 or 128 bits), which 8 `random_device` calls can fill well |

> [!tip] Best practice
> At minimum, seed `mt19937` through a **`std::seed_seq` filled with 8 values from `std::random_device`**.

### Warming up a PRNG

A poorly seeded PRNG may give **low-quality first results**. **Warming up** means **discarding the first N results** (a few hundred to a few thousand, more for longer periods).

`std::mt19937` seeded through `seed_seq` **already warms up**, so you don't need to. (Older programs discarded one `rand()` result because of a Visual Studio bug.)

### Debugging programs that use random numbers

Random behavior makes bugs hard to reproduce.

> [!tip]
> **While debugging, seed with a fixed value** (e.g. `5`) so the program behaves the same every run. If that seed doesn't show the bug, **increment the seed** until one does. Once fixed, go back to normal seeding.

### FAQ

| Problem | Likely cause |
|---|---|
| **Same sequence every run** | The PRNG isn't seeded (or is seeded with a fixed value). Seed with something that changes per run. |
| **Same number over and over** | You're **reseeding** before each number, or **creating a new generator** for each number |

### Reader point: a modulo shortcut

`mt() % 6 + 1` gives roughly even results, but a distribution is the **correct, unbiased** way, and works for any range.

---

## Summary

| Task | Code |
|---|---|
| **Engine** | `std::mt19937 mt{ ss };` |
| **Range** | `std::uniform_int_distribution die6{ 1, 6 };` then `die6(mt)` |
| **Good seed** | `std::seed_seq` filled with 8 values from `std::random_device` |
| **Simple seed** | `std::random_device{}()` or the clock |
| **Rules** | Seed once, never reseed, pass the generator by reference |
| **Debugging** | Temporarily use a fixed seed |

Next lesson: **8.15 Global random numbers (Random.h)**, which shares one generator across functions and files.