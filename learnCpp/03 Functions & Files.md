## Introduction to functions

A **function** is a **reusable sequence of statements designed to do a particular job**. Functions split a program into small, modular chunks that are easier to organize, test and reuse.

| Term | Meaning |
|---|---|
| **User-defined function** | A function you write yourself |
| **Standard library functions** | Ready-made functions that come with C++ |
| **Function call** (invocation) | Interrupts the current function to run another |
| **Caller** | The function making the call |
| **Callee** | The function being called |
### Function syntax

```cpp
returnType functionName()   // function header
{
    // function body: the statements it executes
}
```

| Part | Meaning |
|---|---|
| **Return type** | For now: `int` for `main()`, `void` otherwise (covered in lesson 2.2) |
| **Function name** | The identifier of the function |
| **`()`** | Tells the compiler this is a function |
| **`{ }` and statements** | The **function body** |

To **call** a function, write its name followed by parentheses: `doPrint();`

> [!warning] Don't forget the `()`
> Without parentheses the function is **not called**, and the code may not even compile.

> [!note]
> For now, a function must be **defined before** it is called (lesson 2.7 shows how to work around this).

### Example and execution flow

```cpp
#include <iostream>

void doPrint()
{
    std::cout << "In doPrint()\n";
}

int main()
{
    std::cout << "Starting main()\n";
    doPrint();
    std::cout << "Ending main()\n";
    return 0;
}
```

```mermaid
sequenceDiagram
    participant M as main()
    participant D as doPrint()
    M->>M: print "Starting main()"
    M->>D: call doPrint()
    D->>D: print "In doPrint()"
    D-->>M: return
    M->>M: print "Ending main()"
```

### Calling a function more than once

A function can be called **as many times as you like**, and it runs once per call. Calling `doPrint()` twice prints `In doPrint()` twice.

### Functions calling functions

`main()` calls `doA()`, which calls `doB()`:

```mermaid
flowchart TD
    M["main()"] -->|"calls"| A["doA()"]
    A -->|"calls"| B["doB()"]
    B -->|"returns"| A
    A -->|"returns"| M
```

Output:

```
Starting main()
Starting doA()
In doB()
Ending doA()
Ending main()
```

### Nested functions are not allowed

C++ doesn't allow a function **defined inside another function**.

```cpp
int main()
{
    void foo() { }   // ILLEGAL: nested function
}
```

Define it **outside**, then call it from `main()`:

```cpp
void foo() { }

int main()
{
    foo();
}
```

> [!note] "foo"
> `foo`, `bar` and `baz` are **metasyntactic variables**: placeholder names used when the name doesn't matter.

---
## Function return values

### The problem

A function can't hand a value back to its caller by itself. In this attempt, the user's input is **lost** when `getValueFromUser()` ends, so `num` is never set.

```cpp
void getValueFromUser()   // returns nothing
{
    int input{};
    std::cin >> input;    // value lost when the function ends
}
```

### Returning a value

Two things are needed:

| Step | What | Example |
|---|---|---|
| 1 | Set the **return type** (before the function name) | `int getValueFromUser()` |
| 2 | Use a **return statement** (`return expression;`) | `return input;` |

The return type only says **what type** is returned, not which value.

```mermaid
flowchart LR
    A["return expression;"] --> B["1. Expression is evaluated to a value"]
    B --> C["2. Value is COPIED to the caller (the return value)"]
    C --> D["3. Function exits, control goes back to the caller"]
```

This is called **return by value**. The *return expression* produces the value, and the *return value* is a copy of it.

```cpp
int getValueFromUser()
{
    std::cout << "Enter an integer: ";
    int input{};
    std::cin >> input;
    return input;
}

int main()
{
    int num { getValueFromUser() };   // num gets the returned value
}
```

### What the caller can do with a return value

```cpp
std::cout << returnFive();       // print it
std::cout << returnFive() + 2;   // use it in an expression (prints 7)
returnFive();                    // ignore it: it's discarded, nothing printed
```

> [!tip]
> To use a return value **more than once**, store it in a variable and use the variable.

### main()

The OS calls `main()`. Its statements run in order, and it returns an `int` to the OS.

| Rule | Detail |
|---|---|
| `main()` must return `int` | `void main()` is a compile error |
| `main()` can't be called explicitly | Compile error, though some compilers allow it for C compatibility |
| Not always the first code to run | Global variable initializers run **before** `main()` |

### Status codes

The value returned from `main()` is a **status code** (exit code), passed back to the OS.

| Code | Meaning |
|---|---|
| `0` or `EXIT_SUCCESS` | Ran normally |
| non-zero or `EXIT_FAILURE` | Failure |

`EXIT_SUCCESS` and `EXIT_FAILURE` come from `<cstdlib>` and are the most portable choice.

> [!tip] Best practice
> `main()` should return `0` if the program ran normally.

### Missing return value = undefined behavior

```mermaid
flowchart TD
    A{"Return type is void?"} -->|"Yes"| B["No return value needed"]
    A -->|"No"| C{"Is there a return statement on all paths?"}
    C -->|"Yes"| D["OK"]
    C -->|"No"| E["Undefined behavior"]
    C -->|"It's main()"| F["Implicitly returns 0 (the only exception)"]
```

> [!tip] Best practice
> Make sure non-void functions return a value in **all** cases. Also return a value explicitly from `main()`, for clarity and consistency.

### More rules

- A function returns **only one value** per call (workarounds come in later lessons).
- The return expression can be a literal, a variable, or **any expression**, including another function call.
- The author decides what the value **means** (a status, a calculated result, and so on), so **document it in a comment**.

```cpp
// Asks the user for a value.
// Return value is the integer entered from the keyboard.
int getValueFromUser() { ... }
```

### Reusing functions and DRY

**DRY** means **Don't Repeat Yourself**. Repeated code is longer, harder to read, easier to get wrong, and has to be changed in several places.

```mermaid
flowchart LR
    A["Same input code written twice"] -->|"Move into a function"| B["getValueFromUser()"]
    B --> C["Call it as many times as needed"]
```

```cpp
int x { getValueFromUser() };
int y { getValueFromUser() };
std::cout << x << " + " << y << " = " << x + y << '\n';
```

This is **modular programming**: write a function, test it, then reuse it with confidence.

| Tool | Avoids repeating |
|---|---|
| **Variables** | calculations |
| **Functions** | sequences of statements |
| **Loops** (later) | statements run multiple times |

> [!note]
> DRY is a guideline, not an absolute. Breaking code into pieces that are too small can hurt readability. The opposite of DRY is **WET** ("Write Everything Twice").

---
## Void functions 

A function doesn't have to return a value. Use the return type **`void`** to say it returns nothing. This is called a **non-value returning function** (or void function).

```cpp
void printHi()
{
    std::cout << "Hi\n";
}   // returns to the caller automatically here
```

| Rule | Detail |
|---|---|
| **`return` statement needed?** | No. The function returns to the caller at its closing brace. |
| **Empty `return;` at the end** | Allowed but redundant, so don't write it. |
| **Returning a value** (`return 5;`) | **Compile error** |
| **Used where a value is required** | **Compile error** |

> [!tip] Best practice
> Don't put a `return` statement at the end of a void function.

### Where a value is (and isn't) required

```cpp
printHi();                 // OK: a lone call needs no value
returnFive();              // OK: value is returned, then ignored
std::cout << returnFive(); // OK: value is used
std::cout << printHi();    // ERROR: void gives cout nothing to print
```

---

## Function parameters and arguments 

### The problem

```cpp
#include <iostream>

int getValueFromUser()
{
 	std::cout << "Enter an integer: ";
	int input{};
	std::cin >> input;

	return input;
}

// This function won't compile
void printDouble()
{
	std::cout << num << " doubled is: " << num * 2 << '\n';
}

int main()
{
	int num { getValueFromUser() };

	printDouble();

	return 0;
}
```

`printDouble()` can't see `num`, because `num` is local to `main()`. Defining a new `num` inside `printDouble()` compiles but always prints `0`. The function needs a way to **receive** data from its caller.

### Parameters vs arguments

| Term | Meaning | Where |
|---|---|---|
| **Parameter** | A variable in the function **header**. It is initialized with the caller's value. | `void printValue(int x)` |
| **Argument** | The **value** the caller passes in | `printValue(6)` |

```cpp
void doPrint()              // no parameters
void printValue(int x)      // one parameter
int add(int x, int y)       // two parameters, separated by commas

doPrint();                  // no arguments
printValue(6);              // argument: 6
add(2, 3);                  // arguments: 2 and 3
```

### Pass by value

When a function is called, its parameters are created and each **argument's value is copied** into the matching parameter. This is **pass by value**, and these parameters are **value parameters**.

```mermaid
flowchart LR
    A["printValues(6, 7)"] --> B["parameter x created = 6"]
    A --> C["parameter y created = 7"]
    B --> D["Function body runs with x and y"]
    C --> D
```

- The number of arguments must (generally) **match** the number of parameters.
- An argument can be **any valid expression** (a literal, a variable, a calculation or a function call).

### Fixed program

```cpp
void printDouble(int value)
{
    std::cout << value << " doubled is: " << value * 2 << '\n';
}

int main()
{
    int num { getValueFromUser() };
    printDouble(num);                  // num is copied into value
}
```

**Compact form** (use a return value directly as an argument):

```cpp
printDouble(getValueFromUser());
```

### Parameters and return values together

A function can take input, calculate, and return a result.

```cpp
int add(int x, int y) { return x + y; }

std::cout << add(4, 5);   // prints 9
```

### How arguments evaluate

| Call | Evaluates to | Result |
|---|---|---|
| `add(4, 5)` | `4 + 5` | `9` |
| `add(1 + 2, 3 * 4)` | `add(3, 12)` | `15` |
| `add(a, a)` with `a = 5` | `add(5, 5)` | `10` |
| `add(1, multiply(2, 3))` | `add(1, 6)` | `7` |
| `add(1, add(2, 3))` | `add(1, 5)` | `6` |

**Nested calls:** the inner call is evaluated first, and its return value becomes the argument for the outer call.

### Unreferenced and unnamed parameters

An **unreferenced parameter** exists but isn't used in the body. The compiler warns about it.

```cpp
void doSomething(int count) { }      // warning: unreferenced parameter
void doSomething(int) { }            // OK: unnamed parameter, no warning
void doSomething(int /*count*/) { }  // OK: name kept in a comment
```

**Why would one exist?** A function used to need the value, but removing the parameter would break every existing call.

> [!tip] Best practice
> If a parameter isn't used, **don't name it**. You can keep the name in a comment.

---
## Introduction to local scope

### Local variables

**Local variables** are variables defined inside a function body. **Function parameters** are generally treated as local variables too.

```cpp
int add(int x, int y)   // x and y: local (parameters)
{
    int z{ x + y };     // z: local
    return z;
}
```

### Lifetime (runtime property)

An object's **lifetime** is the time between its creation and its destruction. It is decided **at runtime**.

| Local variable | Created | Destroyed |
|---|---|---|
| **Parameter** | When the function is entered | At the end of the function |
| **Body variable** | At its point of definition | At the closing `}` of the block it's in |

Local variables are destroyed in the **opposite order** of creation (`z`, then `y`, then `x`).

```mermaid
flowchart LR
    A["add(5, 6) called"] --> B["x, y created"]
    B --> C["z created"]
    C --> D["return z"]
    D --> E["z, y, x destroyed"]
```

- A variable stays alive during calls to other functions. `x` in `main()` is still alive while `doSomething()` runs.
- Destroying an object usually does **nothing** except make it invalid. Using an object **after** it is destroyed is **undefined behavior**.
- The compiler may create or destroy objects slightly earlier or later for optimization, but the guarantees above always hold.

### Scope (compile-time property)

**Scope** decides **where an identifier can be seen and used**. Using an identifier that is out of scope is a **compile error**.

Local variables have **local scope** (block scope): usable from the **point of definition** to the **end of the innermost `{ }`** containing it.

```cpp
int main()
{
    // x can't be used here (not in scope yet)
    int x{ 0 };      // x enters scope
    doSomething();   // x is NOT visible inside doSomething()
    return 0;
}                    // x goes out of scope
```

```mermaid
flowchart LR
    A["Before definition: out of scope"] --> B["Definition: enters scope"]
    B --> C["In scope: usable"]
    C --> D["Closing brace: goes out of scope and is destroyed"]
```

### Scope vs lifetime

| | Scope | Lifetime |
|---|---|---|
| **Applies to** | Identifiers (names) | Objects |
| **Decided at** | Compile time | Runtime |
| **Question answered** | "Can I use this name here?" | "Does this object exist right now?" |
| **Violation causes** | Compile error | Undefined behavior |

- **Out of scope:** an identifier that can't be accessed at a given place in the code.
- **Going out of scope:** an *object* reaching the end of the scope it was created in. For local variables, it's destroyed at that point.

### Functional separation

Local variables in different functions are **completely separate**, even with the same names. `x` and `y` in `main()` have nothing to do with `x` and `y` in `add()`.

```mermaid
flowchart LR
    subgraph main["main()"]
        M["x = 5, y = 6"]
    end
    subgraph add["add(int x, int y)"]
        A["x = 5, y = 6 (copies)"]
    end
    M -->|"values copied"| A
```

> [!note] Key insight
> Local names are visible only inside their own function, so you can name variables **without worrying about other functions**. This keeps functions independent.

### Where to define local variables

> [!tip] Best practice
> Define local variables **as close to their first use as reasonable**.

```cpp
std::cout << "Enter an integer: ";
int x{};         // defined here...
std::cin >> x;   // ...and used here
```

Defining everything at the top of the function (the old C style) is worse. Intent is unclear, the right initial value may not be known yet, and a variable's definition can end up far from where it's used.

### Parameter vs local variable

```mermaid
flowchart TD
    A{"Will the caller pass in the initial value?"} -->|"Yes"| B["Use a function PARAMETER"]
    A -->|"No"| C["Use a LOCAL variable"]
```

Wrong (the caller must pass a value that is never used):

```cpp
int getValueFromUser(int val) { std::cin >> val; return val; }
```

Right:

```cpp
int getValueFromUser()
{
    int val{};
    std::cin >> val;
    return val;
}
```

### Temporary objects

```cpp
#include <iostream>

int getValueFromUser()
{
 	std::cout << "Enter an integer: ";
	int input{};
	std::cin >> input;

	return input; // return the value of input back to the caller
}

int main()
{
	std::cout << getValueFromUser() << '\n'; // where does the returned value get stored?

	return 0;
}
```

A **temporary (anonymous) object** is an unnamed object the **compiler creates** to hold a value needed only briefly.

```cpp
std::cout << getValueFromUser() << '\n';   // returned value lives in a temporary
```

| Property | Temporary object |
|---|---|
| **Name** | None |
| **Scope** | None (scope belongs to identifiers) |
| **Destroyed** | At the end of the **full expression** that created it, before the next statement |

- **Return by value** returns a temporary holding a **copy** of the value. That's how the value survives after the local variable is destroyed.
- In modern C++ (C++17), the compiler often **skips creating the temporary** and initializes the target directly.
---
## Why functions are useful 

Putting everything in `main()` works for tiny programs, but functions help as programs grow.

| Benefit | Meaning |
|---|---|
| **Organization** | Split a complex program into small, manageable chunks. A function is like a mini-program you can write without thinking about the rest. |
| **Reusability** | Write once, call many times. This avoids duplicated code (DRY) and copy/paste errors. |
| **Testing** | Less code to test, and a tested function needs no retesting unless it changes. |
| **Extensibility** | Change the function in **one place** and every call gets the change. |
| **Abstraction** | To use a function you only need its **name, inputs, outputs and location**, not how it works. |

### When to make something a function

```mermaid
flowchart TD
    A["Code you're writing"] --> B{"Repeated more than once?"}
    B -->|"Yes"| F["Make it a function"]
    B -->|"No"| C{"Clear inputs and outputs (especially if complicated)?"}
    C -->|"Yes"| F
    C -->|"No"| D{"Too long or hard to understand?"}
    D -->|"Yes"| E["Split into sub-functions (refactoring)"]
    D -->|"No"| G["Leave it in place"]
```

- A function should do **one task only**. Examples of good candidates: sorting a list, rolling a 6-sided die.
- Many beginner programs have **3 subtasks**: read input, calculate a value, print it. For longer programs, make each one its own function.
- Don't combine **calculating** and **printing** in one function. The calculating function should **return** the value and let the caller decide what to do with it.

---

## Forward declarations and definitions

### The problem

The compiler reads a file **top to bottom**. If `main()` calls `add()` before `add()` is defined, you get `identifier not found`.

```cpp
int main() { add(3, 4); }          // ERROR: add not known yet
int add(int x, int y) { return x + y; }
```

> [!tip] Best practice
> One error can cause several related ones. **Fix the first error, then recompile.**

### Two fixes

```mermaid
flowchart TD
    A["Compiler doesn't know the function yet"] --> B["Option 1: reorder definitions"]
    A --> C["Option 2: forward declaration"]
    B --> B1["Define add() above main()"]
    B --> B2["Fails for circular calls (A calls B and B calls A)"]
    C --> C1["Declare add() above main(), define it anywhere later"]
```

### Forward declaration (function prototype)

A **forward declaration** tells the compiler an identifier exists **before** it is defined. For a function, use a **function declaration**: return type, name, parameter types, then a semicolon, with **no body**.

```cpp
int add(int x, int y);   // forward declaration

int main()
{
    std::cout << add(3, 4);   // OK: the compiler knows add()
}

int add(int x, int y)         // definition, later
{
    return x + y;
}
```

- Parameter **names are optional** (`int add(int, int);` is valid).
- **Keep the names anyway**: they show what each parameter means.
- Easy way to write one: copy the function header and add `;`.

**Why use forward declarations instead of reordering?**
- The caller and callee are in **different files** (the usual reason).
- To arrange functions in any order that reads well.
- To resolve **circular calls**.

### Declared but never defined

| Situation | Result |
|---|---|
| Declared, **never called** | Compiles and runs fine |
| Declared and **called**, but never defined | Compiles, then the **linker fails** (`unresolved external symbol`) |

### Declaration vs definition

| Term | Meaning | Example |
|---|---|---|
| **Declaration** | Tells the compiler about an identifier and its type | `int add(int x, int y);` or `int x;` |
| **Definition** | Implements a function or **creates** a variable. **Every definition is also a declaration.** | `int add(int x, int y) { ... }` or `int x;` |
| **Pure declaration** | A declaration that is **not** a definition | `int add(int x, int y);` |
| **Initialization** | Gives a defined object its initial value | `int x { 2 };` |

In everyday speech, "declaration" usually means a *pure* declaration, and "definition" means a definition that is also a declaration.

For most uses, a **declaration is enough** for the compiler. For `add(5, 6)` it only needs to know the types, not the body.

### One definition rule (ODR)

```mermaid
flowchart TD
    ODR["One Definition Rule"] --> P1["Part 1: within a file, one definition per name in a scope"]
    ODR --> P2["Part 2: within a program, one definition per function or variable"]
    ODR --> P3["Part 3: types, templates, inline functions and variables may repeat across files if identical"]
    P1 --> E1["Violation: compiler error (redefinition)"]
    P2 --> E2["Violation: linker error (redefinition)"]
    P3 --> E3["Violation: undefined behavior"]
```

- Definitions in **different scopes** don't violate the rule: a local `x` in `main()` and a parameter `x` in `add()` are separate.
- Functions with the **same name but different parameters** are distinct (overloading, lesson 11.1).

---
## Programs with multiple code files (lesson 2.8)

Large programs are split into several files for organization and reuse.

> [!tip] Best practice
> Give new code files a **`.cpp`** extension.

### Adding a file

| Setup | How |
|---|---|
| **Visual Studio** | Right-click Source Files → Add → New Item → C++ File (.cpp). A file made from the File menu must be added manually (Add → Existing Item). |
| **Code::Blocks** | File → New → File → C/C++ source → C++, name it with `.cpp`, click **All** to select all build targets |
| **GCC** | List every file: `g++ main.cpp add.cpp -o main` |
| **VS Code** | Create the file, then in `tasks.json` replace `"${file}",` with each file name (`"main.cpp",` `"add.cpp",`), or use `"${fileDirname}/**.cpp"` (Unix) / `"${fileDirname}\\**.cpp"` (Windows) |
| **CMake (CLion)** | Add the file to `add_executable(...)` |

> [!warning]
> Every new `.cpp` file must be **added to the project** so it gets compiled.

### The problem

The compiler compiles **each file separately** and **forgets** what it saw in other files.

```cpp
// add.cpp
int add(int x, int y) { return x + y; }

// main.cpp
std::cout << add(3, 4);   // ERROR: add not found (the compiler never saw add.cpp)
```

Reordering won't work here because the function is in **another file**. The fix is a **forward declaration**:

```cpp
// main.cpp
#include <iostream>

int add(int x, int y);   // tells main.cpp that add() exists elsewhere

int main()
{
    std::cout << add(3, 4);
}
```

The **linker** then connects the call in `main.cpp` to the definition in `add.cpp`.

**Why the compiler works this way:**
- Files can be compiled in **any order**.
- A changed file is the **only one** that needs recompiling.
- It reduces naming conflicts between files.

> [!tip]
> Each file that uses `std::cout` or `std::cin` needs its **own** `#include <iostream>`.

### How an identifier is connected to its definition

```mermaid
flowchart TD
    A["Identifier used in a file"] --> B{"Declaration or definition seen earlier in this file?"}
    B -->|"No"| C["Compiler error at the point of use"]
    B -->|"Yes"| D{"Definition in the same file?"}
    D -->|"Yes"| E["Compiler connects it"]
    D -->|"No"| F{"Definition in another file, visible to the linker?"}
    F -->|"Yes"| G["Linker connects it"]
    F -->|"No"| H["Linker error: unresolved external symbol"]
```

### Something went wrong?

| Symptom | Likely cause |
|---|---|
| **Compiler error:** `add` not defined in `main.cpp` | Forgot the **forward declaration** |
| **Linker error:** unresolved external symbol | `add.cpp` isn't being compiled and linked (see below) |

If you get the linker error, check that:
- the compile output lists **both** `main.cpp` and `add.cpp`
- `add.cpp` is in the project and in the **right** project
- it isn't set to *exclude from build*, in **every** configuration (Debug and Release)
- your compile command or `tasks.json` includes **all** files

> [!warning]
> **Don't `#include "add.cpp"`.** It may compile here, but it causes naming conflicts and other problems as programs grow.

### Quiz answer: split into two files

```cpp
// input.cpp
#include <iostream>

int getInteger()
{
    std::cout << "Enter an integer: ";
    int x{};
    std::cin >> x;
    return x;
}
```

```cpp
// main.cpp
#include <iostream>

int getInteger();   // forward declaration

int main()
{
    int x{ getInteger() };
    int y{ getInteger() };

    std::cout << x << " + " << y << " is " << x + y << '\n';
    return 0;
}
```

---

## Naming collisions and namespaces 

### Naming collisions

C++ requires every identifier to be **unambiguous**. If two identical identifiers can't be told apart, you get a **naming collision**.

| Where the duplicates are | Error from |
|---|---|
| **Same file** | Compiler |
| **Different files** of the same program | **Linker** (even if the function is never called) |

```cpp
// a.cpp
void myFcn(int x) { ... }

// main.cpp
void myFcn(int x) { ... }   // linker error: two definitions of myFcn
```

Local scope stops local variables from colliding, but it doesn't help with **function names**.

### Scope regions and namespaces

A **scope region** is an area of code where declared names are distinct from names in other scopes (like two cities that each have a Front Street). Names must be unique **within** a region, but can repeat **across** regions.

A **namespace** is a scope region you create or use to group names, so they can't collide with identical names elsewhere.

```mermaid
flowchart LR
    subgraph NS1["namespace math"]
        A["add()"]
    end
    subgraph NS2["global namespace"]
        B["add()"]
    end
    NS1 --- C["No collision: same name, different scopes"]
    NS2 --- C
```

> [!note] Key insight
> A namespace may contain only **declarations and definitions**. Executable statements are only allowed inside a definition, such as a function body.

### The global namespace

Any name **not** inside a class, function or namespace is in the **global namespace** (global scope).

```cpp
void foo();     // OK: function declaration
int main() { }  // OK: function definition
int y { 5 };    // compiles, but discouraged (non-const global variable)
x = 5;          // ERROR: executable statements aren't allowed here
```

- Global names are in scope from their declaration to the **end of the file**.
- Avoid non-const global variables.

### The `std` namespace

The standard library used to live in the global namespace, so its names could clash with yours, and new library additions could break old code. So it was moved into the namespace **`std`**. The name `std::cout` really means "`cout`, which lives in `std`".

| Way to access | Example | Verdict |
|---|---|---|
| **Qualified name** (explicit prefix) | `std::cout << "Hi";` | **Recommended.** It's unambiguous. |
| **Using-directive** | `using namespace std;` then `cout << "Hi";` | **Avoid** |

`::` is the **scope resolution operator**. The name on the left is the namespace, and an empty left side means the global namespace.

### Why `using namespace std;` is bad

```mermaid
flowchart TD
    A["using namespace std;"] --> B["Every std name is accessible without a prefix"]
    B --> C["Your own names can collide with std names"]
    B --> D["New std additions in future C++ versions can break your code"]
    C --> E["Defeats the purpose of namespaces"]
    D --> E
```

```cpp
using namespace std;
int cout() { return 5; }   // your own cout

cout << "Hello";           // ERROR: which cout, ours or std::cout?
```

> [!warning]
> Don't put `using namespace std;` at the top of a program or in header files.

> [!tip] Best practice
> Use **explicit namespace prefixes** (`std::`) to access names in a namespace.

### Curly braces and indentation

Braces mark a **nested scope region**. Parameters belong to the function's scope even though they sit outside the braces. Code in a nested scope is **indented one level**, while `#include` lines and function definitions in the global scope are not.

```cpp
#include <iostream>        // global scope, not indented

void foo(int x)            // foo is global; x belongs to foo's scope
{
    std::cout << x;        // inside foo: indented
}                          // x goes out of scope here
```

---
## Introduction to the preprocessor

Before compilation, each `.cpp` file goes through a **preprocessing** phase run by the **preprocessor**. It changes the file's text **temporarily** (in memory or temp files) and never modifies your original files.

```mermaid
flowchart LR
    A[".cpp file"] --> B["Preprocessor: handles # directives, strips comments"]
    B --> C["Translation unit"]
    C --> D["Compiler"]
    D --> E["Object file"]
    E --> F["Linker"]
    F --> G["Executable"]
```

- The preprocessor's output is called a **translation unit**, and that is what the compiler compiles.
- A translation unit is usually one `.cpp` file plus all the headers it `#include`s (recursively).
- **Translation** is the whole process: preprocessing, compiling and linking.

### Preprocessor directives

**Directives** are instructions that start with `#` and end at a **newline** (**not** a semicolon). The preprocessor doesn't understand C++ syntax. Directives have their own syntax.

> [!note] Key insight
> The preprocessor's output contains **no directives**, only the results of processing them.

> [!note]
> `using namespace std;` is **not** a preprocessor directive.

### `#include`

The preprocessor **replaces** the `#include` line with the **contents of the included file**, then preprocesses that content too (so nested includes work recursively).

```cpp
#include <iostream>   // replaced by the contents of iostream
```

### Macros (`#define`)

A **macro** is a rule that converts input text into replacement text.

| Type | Syntax | Notes |
|---|---|---|
| **Object-like with substitution text** | `#define MY_NAME "Alex"` | Every later `MY_NAME` is replaced by `"Alex"`. Legacy style, so **avoid**. |
| **Object-like without substitution text** | `#define USE_YEN` | Used for **conditional compilation**. Generally acceptable. |
| **Function-like** | acts like a function | Generally **unsafe**, so use a normal function instead |

```cpp
#define MY_NAME "Alex"
std::cout << MY_NAME;     // becomes: std::cout << "Alex";
```

> [!tip] Best practice
> - Write macro names in **ALL_UPPERCASE** with underscores between words.
> - **Avoid macros with substitution text** unless there's no alternative.

## Conditional compilation

**Conditional compilation** directives tell the preprocessor **whether to include a block of code** in the compiled program. The three most common are `#ifdef`, `#ifndef` and `#endif`.

| Directive | Code is compiled if... | Equivalent form |
|---|---|---|
| `#ifdef X` | `X` **has** been `#define`d | `#if defined(X)` |
| `#ifndef X` | `X` has **not** been `#define`d | `#if !defined(X)` |
| `#endif` | (ends the block) | |

```mermaid
flowchart TD
    A["#ifdef NAME"] --> B{"NAME defined?"}
    B -->|"Yes"| C["Block is compiled"]
    B -->|"No"| D["Block is ignored"]
    E["#ifndef NAME"] --> F{"NAME defined?"}
    F -->|"No"| G["Block is compiled"]
    F -->|"Yes"| H["Block is ignored"]
```

### `#ifdef` example

```cpp
#define PRINT_JOE

int main()
{
#ifdef PRINT_JOE
    std::cout << "Joe\n";    // compiled: PRINT_JOE is defined
#endif

#ifdef PRINT_BOB
    std::cout << "Bob\n";    // ignored: PRINT_BOB is not defined
#endif
}
```

Output: `Joe`

### `#ifndef` example

```cpp
#ifndef PRINT_BOB
    std::cout << "Bob\n";    // compiled: PRINT_BOB was never defined
#endif
```

Output: `Bob`

### `#if 0`: disable a block of code

`0` is always false, so everything up to `#endif` is skipped. It works like a comment, but it **can safely contain `/* */` comments** (which can't be nested).

```cpp
std::cout << "Joe\n";

#if 0
    std::cout << "Bob\n";
    /* a multi-line comment is fine here */
    std::cout << "Steve\n";
#endif
```

Output: `Joe`

To turn the code back on, change `#if 0` to `#if 1` (always true).

> [!tip] Remember
> - `#ifdef` and `#ifndef` check whether a name was `#define`d.
> - Every `#if...` needs a matching `#endif`.
> - `#if 0` hides code, `#if 1` brings it back.
### Macros inside other directives

Usually **no substitution** happens when a macro name appears inside another directive. That's why `#ifdef PRINT_JOE` works even though `PRINT_JOE` is defined as nothing. (`#if` and `#elif` are exceptions.)

```cpp
#define FOO 9
#ifdef FOO                  // FOO NOT replaced (part of a directive)
    std::cout << FOO;       // FOO replaced by 9 (normal code)
#endif
```

---
## Scope of `#define`

### Rule

A `#define` is active **from the line where it appears to the end of that file**. It has **nothing to do with functions or `{ }` blocks**, because the preprocessor doesn't understand C++.

```mermaid
flowchart LR
    A["#define MY_NAME"] --> B["Active for all lines below it"]
    B --> C["End of file: macro is discarded"]
```

### 1. Functions don't limit a `#define`

```cpp
void foo()
{
#define MY_NAME "Alex"   // looks local to foo()...
}

int main()
{
    std::cout << MY_NAME;   // ...but works here, printing "Alex"
}
```

This behaves the same as defining it before or after `foo()`.

> [!tip] Best practice
> Put `#define`s **outside functions** to avoid confusion.

### 2. `#include` copies `#define`s into the file

`#include` pastes the header's contents in, **including its `#define`s**, which are then processed in order.

```cpp
// Alex.h
#define MY_NAME "Alex"

// main.cpp
#include "Alex.h"        // MY_NAME is now defined here
std::cout << MY_NAME;    // "Alex"
```

### 3. Other files are not affected

Defined names are **discarded** after each file is processed, so a `#define` in one `.cpp` doesn't reach another `.cpp` (unless it's `#include`d).

```cpp
// main.cpp
void doSomething();
#define PRINT              // only affects main.cpp
int main() { doSomething(); }

// function.cpp
#ifdef PRINT               // PRINT is not defined in this file
    std::cout << "Printing!\n";
#endif
#ifndef PRINT
    std::cout << "Not printing!\n";   // this runs
#endif
```

Output: `Not printing!`

```mermaid
flowchart LR
    subgraph M["main.cpp"]
        A["#define PRINT"]
    end
    subgraph F["function.cpp"]
        B["PRINT is NOT defined"]
    end
    A -. "no effect" .-> B
```
---
## Header files (lesson 2.11)

#### Forward Declaration

add.cpp:

```cpp
int add(int x, int y)
{
    return x + y;
}
```

main.cpp:

```cpp
#include <iostream>

int add(int x, int y); // forward declaration using function prototype

int main()
{
    std::cout << "The sum of 3 and 4 is " << add(3, 4) << '\n';
    return 0;
}
// output :
// The sum of 3 and 4 is 7
```

**1. Compile: each file separately**

The compiler compiles `main.cpp` on its own. When it reaches `add(3, 4)`, the forward declaration tells it that `add` is a function taking two `int`s and returning an `int`. That's enough to check the call is valid, so it **assumes the definition exists somewhere** and leaves a placeholder in the object file.
```mermaid

flowchart LR
    M["main.cpp (has the declaration)"] -->|"compile"| MO["main.o: call to add() with the address unknown"]
    A["add.cpp (has the definition)"] -->|"compile"| AO["add.o: contains add()"]
    MO -->|"linker"| E["Executable"]
    AO -->|"linker"| E
 ```
 
    
    
**2. Link: the linker connects them**

The **linker** takes all object files, finds the `add` that `main.o` was waiting for inside `add.o`, and fills in the address.

### The problem

With multiple files, each file needs **forward declarations** for the functions it uses from other files. Copy/pasting them doesn't scale: 5 files with 10 declarations each means 50 copies, and 100 files with 100 each means 10,000.

### The solution: header files

A **header file** holds a group of related **forward declarations**, so you write them once and import them wherever needed.

- Usual extension: **`.h`** (you may also see `.hpp` or none)
- Imported with `#include`, which **copies the file's contents** into the including file at that point

> [!note] Key insight
> Headers let you put declarations in **one place** and import them anywhere. If a declaration changes, you update it **once**.

```mermaid
flowchart LR
    H["add.h: int add(int x, int y);"] -->|"#include"| M["main.cpp"]
    H -->|"#include"| A["add.cpp"]
    M --> C["Compiler knows add()"]
    A --> C
```

### Standard library headers

`std::cout` isn't defined in your program. It's **forward declared in `<iostream>`**. `#include <iostream>` copies those declarations into your file.

Without the header, you'd have to type every `std::cout` declaration yourself in every file, and update them all whenever they changed.

### Writing your own header

A header file has only two parts:

| Part | Purpose |
|---|---|
| **Header guard** | Prevents double inclusion (next lesson, 2.12) |
| **Content** | Forward declarations of what other files should see |

**add.h**

```cpp
// (a header guard belongs here, covered in lesson 2.12)

int add(int x, int y);   // function prototype (don't forget the semicolon)
```

**add.cpp**

```cpp
#include "add.h"

int add(int x, int y)
{
    return x + y;
}
```

**main.cpp**

```cpp
#include "add.h"
#include <iostream>

int main()
{
    std::cout << "The sum of 3 and 4 is " << add(3, 4) << '\n';
    return 0;
}
```

## How `main.cpp` finds `add()` in `add.cpp`

`main.cpp` never mentions `add.cpp`. The files are connected by the **build** (compiler and linker), not by your code.

### 1. Compile: each file separately

The compiler compiles `main.cpp` on its own. When it reaches `add(3, 4)`, the forward declaration tells it that `add` is a function taking two `int`s and returning an `int`. That's enough to check the call is valid, so it **assumes the definition exists somewhere** and leaves a placeholder in the object file.

```mermaid
flowchart LR
    M["main.cpp (has the declaration)"] -->|"compile"| MO["main.o: call to add() with the address unknown"]
    A["add.cpp (has the definition)"] -->|"compile"| AO["add.o: contains add()"]
    MO -->|"linker"| E["Executable"]
    AO -->|"linker"| E
```

### 2. Link: the linker connects them

The **linker** takes all object files, finds the `add` that `main.o` was waiting for inside `add.o`, and fills in the address.


> [!warning] Use **double quotes** for your own headers
> `#include "add.h"` (not `<add.h>`)


> [!tip] Best practices
> - Prefer the **`.h`** suffix for header files, unless your project follows another convention.
> - If a header is paired with a code file, give both the **same base name** (`add.h` and `add.cpp`).

### Don't put definitions in headers

Putting a **function or variable definition** in a header breaks the **one-definition rule (ODR)** when the header is included in more than one `.cpp` file.

```cpp
//add.h
// We really should have a header guard here, but will omit it for simplicity (we'll cover header guards in the next lesson)

// definition for add() in header file -- don't do this!
int add(int x, int y)
{
    return x + y;
}
```

```cpp
//main.cpp
#include "add.h" // Contents of add.h copied here
#include <iostream>

int main()
{
    std::cout << "The sum of 3 and 4 is " << add(3, 4) << '\n';

    return 0;
}
```

```cpp
//add.cpp
#include "add.h" // Contents of add.h copied here
```

```cpp
//main.cpp(after preprocessing)

// from add.h:
int add(int x, int y)
{
    return x + y;
}

// contents of iostream header here

int main()
{
    std::cout << "The sum of 3 and 4 is " << add(3, 4) << '\n';

    return 0;
}
```

```mermaid
flowchart TD
    H["add.h contains the DEFINITION of add()"] --> M["main.cpp includes it: has add()"]
    H --> A["add.cpp includes it: has add()"]
    M --> L["Linker sees two definitions of add()"]
    A --> L
    L --> E["Linker error (ODR part 2 violated)"]
```

Each file compiles fine on its own, and the error only appears at **link time**.

> [!tip] Best practice
> Don't put function or variable definitions in headers (for now). Later lessons cover things that **are** safe there: inline functions and variables, types, and templates.

### Source files should include their paired header

`add.cpp` should `#include "add.h"`. This lets the compiler catch mismatches **at compile time** instead of link time.

```cpp
// add.h
int add(int x, int y);

// add.cpp
#include "add.h"
double add(int x, int y) { ... }   // compile error: return type doesn't match the declaration
// consider default main.cpp here

```

- It works for a mismatched **return type**.
- It does **not** catch a mismatched **parameter type**, because the compiler assumes it's a different overload.
- Without the include, the problem only shows up at link time.

> [!tip] Best practice
> Source files should `#include` their paired header.

### Don't `#include` `.cpp` files

| Problem |
|---|
| Can cause naming collisions between source files |
| Hard to avoid ODR violations in big projects |
| A change recompiles every file that includes it, which is slow |
| It's non-conventional |

> [!tip]
> If the project only compiles when you `#include` a `.cpp` file, that file **isn't being compiled** as part of the project. Add it to the project or compile command instead.

### Troubleshooting

| Error | Check |
|---|---|
| **`add.h` not found** | The real filename (not `add`, `add.h.txt` or `add.hpp`), and that it's in the same folder as your code |
| **Linker: `add` not defined** | `add.cpp` is added to the project and compiled |

### Angled brackets vs double quotes

```mermaid
flowchart TD
    A["#include"] --> B{"Which form?"}
    B -->|"#include &lt;iostream&gt;"| C["Searches ONLY the include directories (compiler, OS, third-party headers)"]
    B -->|"#include &quot;add.h&quot;"| D["Searches the CURRENT directory first, then the include directories"]
```

| Form | Use for |
|---|---|
| **`<...>`** | Headers from the compiler, OS or installed third-party libraries |
| **`"..."`** | Headers **you wrote** (or expected in the current directory) |

### Why `iostream` has no `.h`

| Header type | Naming | Example | Names go in |
|---|---|---|---|
| C++ (new) | `<xxx>` | `iostream` | `std` namespace |
| C compatibility (new) | `<cxxx>` | `cstddef` | `std` (and optionally global) |
| C++ (old) | `<xxx.h>` | `iostream.h` | Global namespace |
| C compatibility (old) | `<xxx.h>` | `stddef.h` | Global (and optionally `std`) |

**History:** originally everything was in `.h` headers in the global namespace. When the standard library moved into `std`, the new **extensionless** headers were added so old programs using `.h` headers kept working.

> [!tip] Best practice
> Use standard headers **without** `.h` (`<iostream>`). Your **own** headers keep `.h`. Avoid relying on names appearing in the optional locations (global vs `std`).

### Including headers from other directories

**Bad:** putting the relative path in the code, because it ties your code to the folder layout.

```cpp
#include "headers/myHeader.h"
#include "../moreHeaders/myOtherHeader.h"
```

**Better:** tell the compiler where to look (an **include path**), so you change one setting if the layout changes.

| Setup | How |
|---|---|
| **Visual Studio** | Project Properties → VC++ Directories → Include Directories |
| **Code::Blocks** | Project → Build Options → Search directories |
| **GCC** | `g++ -o main -I./source/includes main.cpp` (no space after `-I`) |
| **VS Code** | Add `"-I./source/includes",` to `tasks.json` args |
| **CMake (CLion)** | `target_include_directories(MyProject PRIVATE source/includes)` |

### Headers can include other headers

A header that uses something from another header should `#include` it.

```cpp
// Foo.h
#include <string_view>             // needed for std::string_view
std::string_view getApplicationName();
```

### Transitive includes

Including a header also pulls in everything **that header includes**, and so on. These are **transitive includes**.

> [!warning]
> **Don't rely on transitive includes.** Header internals can change between systems or versions, so your code could stop compiling. **Explicitly include every header your file needs.**

**"I didn't include `<someheader>` and it worked!"** Another header you included (e.g. `<iostream>`) probably included it for you. It may not work on another machine.

### Order of includes

If header A needs B but forgets to include it:

| Your include order | Result |
|---|---|
| B before A | Compiles, **hiding the bug** |
| A before B | Compile error, **exposing the bug** (preferable) |

> [!tip] Best practice: include order
> 1. **The paired header** (`add.cpp` includes `"add.h"`)
> 2. **Other headers from the same project** (`"mymath.h"`)
> 3. **Third-party library headers** (`<boost/...>`)
> 4. **Standard library headers** (`<iostream>`)
>
> Sort each group **alphabetically**, unless a library's documentation says otherwise.

### Header best practices

- Always use **header guards** (next lesson).
- No variable or function **definitions** in headers (for now).
- Give a header the **same name** as its source file (`grades.h` and `grades.cpp`).
- Each header has **one specific job** and is as **independent** as possible.
- A header should `#include` everything it needs and **compile on its own** when included into a `.cpp` file.
- **Only include what you need.**
- **Don't** `#include` `.cpp` files.
- Put **what it does / how to use it** documentation in the header. Put **how it works** in the source file.
- Be mindful of which headers you need so you don't depend on transitive includes.

---
## Header guards (lesson 2.12)

### The duplicate definition problem

A variable or function can only have **one definition** (the one definition rule). With headers, a definition can easily end up in a file **twice** when one header `#include`s another.

```cpp
// square.h
int getSquareSides() { return 4; }

// wave.h
#include "square.h"

// main.cpp
#include "square.h"
#include "wave.h"     // wave.h includes square.h again
```

After preprocessing, `main.cpp` contains `getSquareSides()` **twice**, which is a compile error. Each file is fine on its own, but `main.cpp` receives the content of `square.h` twice.

> [!note]
> The lesson puts definitions in headers only to demonstrate the problem. You generally shouldn't do this.

### Header guards

A **header guard** (include guard) uses conditional compilation so a header's content is included **only once per file**.

```cpp
#ifndef SQUARE_H
#define SQUARE_H

// declarations (and certain definitions) here

#endif
```

```mermaid
flowchart TD
    A["Header is #included"] --> B{"Is SQUARE_H already defined in this file?"}
    B -->|"No (first time)"| C["#define SQUARE_H and include the content"]
    B -->|"Yes (second time)"| D["Skip the content"]
```

**Naming convention:** the full filename in all caps, with underscores (`square.h` becomes `SQUARE_H`).

> [!tip] Best practice
> **All headers should have header guards.** Even the standard library does (e.g. `_IOSTREAM_`). Do it even if your header has only declarations, because duplicate declarations are harmless but guards are still good practice.

> [!note] Advanced
> Two headers with the same filename in different folders (e.g. `config.h`) can **share a guard name** and break each other. Use a more unique name such as `PROJECT_PATH_FILE_H`.

### The fixed example

```cpp
// square.h
#ifndef SQUARE_H
#define SQUARE_H
int getSquareSides() { return 4; }
#endif

// wave.h
#ifndef WAVE_H
#define WAVE_H
#include "square.h"
#endif
```

```mermaid
flowchart LR
    A["main.cpp includes square.h"] --> B["SQUARE_H defined, content included"]
    B --> C["main.cpp includes wave.h, which includes square.h"]
    C --> D["SQUARE_H already defined, content skipped"]
    D --> E["Only one definition: compiles"]
```

### Guards don't stop inclusion into different files

A guard only prevents **more than one copy per file**. Its macro is **forgotten when each file finishes**, so every `.cpp` that includes the header still gets **one** copy. That is intended, since many files need the same declarations.

```mermaid
flowchart TD
    H["square.h with getSquareSides() DEFINED in it"] --> M["main.cpp gets one copy"]
    H --> S["square.cpp gets one copy"]
    M --> L["Linker: two definitions of getSquareSides()"]
    S --> L
    L --> E["Linker error"]
```

**Fix:** keep only a **declaration** in the header, and put the definition in **one** `.cpp` file.

```cpp
// square.h
#ifndef SQUARE_H
#define SQUARE_H
int getSquareSides();                    // declaration only
int getSquarePerimeter(int sideLength);
#endif

// square.cpp
#include "square.h"
int getSquareSides() { return 4; }       // the one definition
int getSquarePerimeter(int sideLength) { return sideLength * getSquareSides(); }
```

### Why use guards if headers shouldn't contain definitions?

Later you'll put things like **custom types** in headers, and those definitions do belong there. Without guards, a file could get the same type definition twice, which is an error. Build the habit now.

### `#pragma once`

A shorter alternative:

```cpp
#pragma once

// your declarations here
```

| | Header guards | `#pragma once` |
|---|---|---|
| **Who guards the header** | You (`#ifndef`, `#define`, `#endif`) | The compiler |
| **In the C++ standard** | Yes | **No**, but supported almost everywhere |
| **Typing and errors** | More typing, name clashes possible | Simpler and less error-prone |
| **Known weakness** | Name collisions | The same header copied to several locations isn't recognized as identical |

> [!warning]
> Other `#pragma` directives are **compiler-specific**, so don't expect them to work on other compilers.

learncpp uses traditional header guards, but `#pragma once` is generally accepted in modern C++. Many IDEs add it to new headers automatically.

```cpp
// square.h
#pragma once

int getSquareSides();
int getSquarePerimeter(int sideLength);
```

```cpp
// wave.h
#pragma once

#include "square.h"
```

```cpp
// square.cpp
#include "square.h"

int getSquareSides()
{
    return 4;
}

int getSquarePerimeter(int sideLength)
{
    return sideLength * getSquareSides();
}
```

```cpp
// main.cpp
#include "square.h"
#include "wave.h"     // includes square.h again, but #pragma once skips it
#include <iostream>

int main()
{
    std::cout << "a square has " << getSquareSides() << " sides\n";
    std::cout << "a square of length 5 has perimeter length " << getSquarePerimeter(5) << '\n';

    return 0;
}
```

- Put `#pragma once` on the **first line** of the header, with no `#ifndef`, `#define` or `#endif` needed.
- Use **either** `#pragma once` **or** a traditional guard, not both. One reader combined them, which is redundant.
- It works in GCC, Clang and MSVC. It's not in the C++ standard, but support is nearly universal.
- Definitions still don't belong in headers. `getSquareSides()` is **defined in `square.cpp`**, and the header only declares it. `#pragma once` doesn't fix the problem of the same definition being included into different `.cpp` files.

---
## How to design your first programs 

> [!tip] Key insight
> **Design before you code.** Like building a house without a plan, coding without a plan gives you problems that a little thinking ahead would have avoided.

```mermaid
flowchart TD
    A["1. Define your goal"] --> B["2. Define requirements"]
    B --> C["3. Define tools, targets and backup plan"]
    C --> D["4. Break hard problems into easy ones"]
    D --> E["5. Figure out the sequence of events"]
    E --> F["Implementation 1: outline main()"]
    F --> G["Implementation 2: implement and test each function"]
    G --> H["Implementation 3: final testing"]
```

### Design steps

| Step | What to do | Example |
|---|---|---|
| **1. Define your goal** | State it in a sentence or two, as a **user-facing outcome** | "Model how long a ball dropped off a tower takes to hit the ground" |
| **2. Define requirements** | The **constraints** and **capabilities** the solution needs. Focus on **what**, not **how**. | "The user can enter the tower's height", "results within 10 seconds", "testable version in 7 days" |
| **3. Tools, targets, backup plan** | For beginners this is simple: your own system, your IDE, working alone. **Plan a backup.** | See below |
| **4. Break problems down** | Split big tasks into subtasks, repeatedly, until each is trivial | See below |
| **5. Sequence of events** | Decide the **order** of the tasks | See below |

A solution isn't done until it meets **all** requirements.

### Backups

```mermaid
flowchart LR
    A["Copy on the same drive"] --> B["Weak: drive failure loses everything"]
    C["Removable storage (flash drive)"] --> D["Better: still lost to theft or fire"]
    E["Different physical location"] --> F["Best: cloud storage, email, SFTP, or GitHub"]
```

Version control (e.g. GitHub) also lets you **roll back** to earlier versions.

### Step 4: Break hard problems into easy ones

**Top down:** start with the big task and split it.

```mermaid
flowchart TD
    A["Clean the house"] --> B["Vacuum the carpets"]
    A --> C["Clean the bathrooms"]
    A --> D["Clean the kitchen"]
    C --> C1["Scrub the toilet"]
    C --> C2["Wash the sink"]
    D --> D1["Clear the countertops"]
    D --> D2["Clean the countertops"]
    D --> D3["Scrub the sink"]
    D --> D4["Take out the trash"]
```

**Bottom up:** list the small tasks, then **group** them. For "get from bed to work": bedroom things, bathroom things, breakfast things, transportation things.

> [!note] How it maps to code
> - The **top-level task** becomes **`main()`**.
> - The **subtasks** become **functions**.
> - If a function is still too hard, split it into **sub-functions**.
> - A sub-function can also be called by **other** functions, not only the one it was grouped under.

### Step 5: Sequence of events (calculator example)

```mermaid
flowchart LR
    A["Get first number"] --> B["Get operation"]
    B --> C["Get second number"]
    C --> D["Calculate result"]
    D --> E["Print result"]
```

### Implementation

**1. Outline `main()`** from the sequence. Comment out calls to functions that don't exist yet, or **stub** them (empty placeholder functions) so the program compiles.

```cpp
int main()
{
    // Get first number from user
//    getUserInput();

    // Get mathematical operation from user
//    getMathematicalOperation();

    // Get second number from user
//    getUserInput();

    // Calculate result
//    calculateResult();

    // Print result
//    printResult();

    return 0;
}
```

**2. Implement each function, one at a time:**

```mermaid
flowchart LR
    A["Define the prototype (inputs and outputs)"] --> B["Write the function"]
    B --> C["Test it"]
    C -->|"Works"| D["Remove test code, next function"]
    C -->|"Broken"| E["The bug is in the code you just wrote"]
    E --> B
```

```cpp
int getUserInput()          // no parameters, returns an int
{
    std::cout << "Enter an integer: ";
    int input{};
    std::cin >> input;
    return input;
}

// temporary test code in main():
int value{ getUserInput() };
std::cout << value << '\n';   // remove later
```

> [!warning]
> Don't implement the whole program in one go. Build and test **step by step**.

**3. Final testing:** test the whole program, and fix anything that fails.

### Words of advice

| Advice | Meaning                                                                                                    |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Start simple** | A tiny, reachable first goal beats a grand vision that overwhelms you                                      |
| **Add features over time** | Get the simple version working, then add one feature at a time                                             |
| **One area at a time** | One working task beats six half-working ones                                                               |
| **Test as you go** | Write a bit, compile, test. Don't write everything and then face hundreds of errors.                       |
| **Don't perfect early code** | First drafts get rewritten, so polish later. Aim for "good enough".                                        |
| **Optimize for maintainability, not performance** | "Premature optimization is the root of all evil" (Knuth). Remove redundancy, split long functions, then--- 

---
