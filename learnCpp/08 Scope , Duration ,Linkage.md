## Compound statements (blocks) (lesson 7.1)

A **compound statement** (**block**) is a group of zero or more statements treated as **one statement**. It's written `{ ... }` and **needs no semicolon** after the closing brace. Function bodies are blocks.

```cpp
if (value >= 0)
{   // block: several statements run when the condition is true
    std::cout << "positive\n";
    std::cout << "double is " << value * 2 << '\n';
}
else
{
    std::cout << "negative\n";
}
```

- Blocks can be **nested** inside other blocks (the enclosing one is the **outer block**, the inner one the **nested block**). Functions can't be nested.
- The **nesting level** is the most blocks you can be inside at one point in a function. The standard says compilers should support 256 levels.

> [!tip] Best practice
> Keep the nesting level to **3 or less**. If you need more, refactor the most-nested blocks into separate functions.

---

## User-defined namespaces (lesson 7.2)

As programs grow, **naming collisions** become much more likely. Putting code in your own **namespace** avoids them (which is why the standard library lives in `std`).

```cpp
namespace Foo            // namespace names starting with a capital letter are recommended
{
    int doSomething(int x, int y) { return x + y; }
}
namespace Goo
{
    int doSomething(int x, int y) { return x - y; }
}
```

Once a function is inside a namespace it's **no longer in the global namespace**, so the call `doSomething(4, 3)` fails to link.

### Reaching a name: `::`

```cpp
Foo::doSomething(4, 3);   // 7
Goo::doSomething(4, 3);   // 1
::print();                // no name on the left: look in the GLOBAL namespace
```

### Identifier lookup inside a namespace

```mermaid
flowchart TD
    A["Unqualified name used inside a namespace"] --> B["1. Look in the same namespace"]
    B -->|"not found"| C["2. Look in each enclosing namespace"]
    C -->|"not found"| D["3. Global namespace (last)"]
```

### Other facts

| Topic | Rule |
|---|---|
| **Declarations in headers** | A forward declaration must be **inside the same namespace** as the definition, or you get compile or link errors |
| **Multiple blocks** | The same namespace can be opened in many files or places, and all of it is one namespace (the standard library does this) |
| **`std` namespace** | **Never add your own code to `std`** (undefined behavior) |
| **Nested namespaces** | `namespace Foo { namespace Goo { ... } }` or the C++17 form `namespace Foo::Goo { ... }`, used as `Foo::Goo::add()` |
| **Namespace aliases** | `namespace Active = Foo::Goo;` shortens long names, and you change only one line if the code moves |

### When to use namespaces

- **Small personal programs:** usually unnecessary.
- **Code others will use:** always namespace it, typically one top-level namespace.
- **Larger organizations:** two or three levels (`Company::Library::Module`). Avoid **more than 3 levels**.

---

## Local variables (lesson 7.3)

| Property | Local variables |
|---|---|
| **Scope** | **Block scope**: from the point of definition to the end of the block (function parameters count as the function's block) |
| **Duration** | **Automatic**: created at the definition, destroyed at the end of the block |
| **Linkage** | **None**: each declaration is a separate object |

- Names must be **unique within a scope**: a local `int x` clashes with a parameter `x`.
- A nested block can **see** the outer block's variables, but the outer block can't see the nested block's.

> [!tip] Best practice
> Define variables **in the most limited existing scope**. Don't create new blocks just to shrink a variable's scope. If you want that, put the code in its own function.

### Quiz answers

| Question | Answer |
|---|---|
| **Scope vs duration vs lifetime** | **Scope**: where an identifier can be accessed (compile time). **Duration**: the rules for when a variable is created and destroyed. **Lifetime**: the actual runtime span between creation and destruction. Locals have **block scope** and **automatic duration**. |

```cpp
int main()
{
    std::cout << "Enter an integer: ";
    int smaller{};  std::cin >> smaller;
    std::cout << "Enter a larger integer: ";
    int larger{};   std::cin >> larger;

    if (smaller > larger)
    {
        std::cout << "Swapping the values\n";
        int temp{ smaller };     // temp created
        smaller = larger;
        larger = temp;
    }                            // temp dies here

    std::cout << "The smaller value is " << smaller << '\n';
    std::cout << "The larger value is " << larger << '\n';
    return 0;
}                                // smaller and larger die here
```

---

## Global variables (lesson 7.4)

A **global variable** is defined **outside any function**, usually at the top of a file below the includes.

```cpp
int g_x {};                 // global variable

namespace Foo { int g_x {}; }   // also a global variable (reach it as Foo::g_x)
```

| Property | Global variables |
|---|---|
| **Scope** | **Global scope** (file scope): from the declaration to the end of the file |
| **Duration** | **Static**: created before `main()` starts, destroyed when the program ends |
| **Initialization** | **Zero-initialized by default** (unlike locals) |
| **Constants** | `const` and `constexpr` globals **must be initialized** |

> [!tip] Best practice
> - Prefer defining globals **inside a namespace**.
> - Consider a **`g_` prefix** (especially in the global namespace) so they're easy to tell from locals and don't shadow or collide.
> - The `g_`, `s_`, `m_` prefixes are fine. The "Hungarian notation is bad" objection is about **type** prefixes like `nAge`.

Non-const globals should generally be avoided (lesson 7.8).

---

## Variable shadowing (lesson 7.5)

A variable in a nested block with the **same name** as an outer variable **hides** it while both are in scope.

```cpp
int apples { 5 };
{
    int apples { 0 };    // hides the outer apples
    apples = 10;         // changes the inner one
}                        // inner apples destroyed
std::cout << apples;     // 5
```

- Without the inner definition, the assignment would change the **outer** variable.
- A local can also shadow a **global**. Use **`::value`** to reach the global.
- You can't reach the shadowed variable otherwise.

> [!tip] Best practice
> **Avoid shadowing.** It causes bugs where the wrong variable is used. A `g_` prefix prevents shadowing globals. Enable `-Wshadow` on GCC and Clang (Visual Studio warns by default).

---

## Internal linkage (lesson 7.6)

**Linkage** decides whether the same identifier in different places refers to the **same entity**.

| Linkage | Meaning |
|---|---|
| **None** | Each declaration is a unique entity (local variables) |
| **Internal** | Usable within **one translation unit** only. Same-named identifiers in other files are independent (no ODR violation). |
| **External** | Visible to the **linker**, usable across files |

### Getting internal linkage

```cpp
static int g_x{};              // non-const globals are external by default, so add static
const int g_y{ 1 };            // const globals are internal by default
constexpr int g_z{ 2 };        // constexpr globals are internal by default
static int add(int x, int y);  // functions are external by default, so add static
```

> [!note] Why `const` is internal by default
> So `const` objects can be placed in headers and `#include`d into many files without an ODR violation, while each file still sees the **definition** (so it can use it in constant expressions).

> [!tip] Best practice
> Give identifiers **internal linkage** when you have a reason to block access from other files. Prefer an **unnamed namespace** over `static` for this (lesson 7.14).

---

## External linkage and variable forward declarations (lesson 7.7)

An identifier with **external linkage** can be used from other files, through a forward declaration.

| Entity | How to use it from another file |
|---|---|
| **Function** (external by default) | Forward declare: `void sayHi();` |
| **Variable** | Forward declare with **`extern`** and **no initializer**: `extern int g_x;` |

```cpp
// a.cpp (definitions)
int g_x { 2 };                 // non-const globals are external by default
extern const int g_y { 3 };    // const needs extern to be external

// main.cpp (forward declarations)
extern int g_x;
extern const int g_y;
```

### `extern` means two things

```mermaid
flowchart TD
    A["extern"] --> B{"Has an initializer?"}
    B -->|"Yes"| C["Definition: gives the variable external linkage (needed for const)"]
    B -->|"No"| D["Forward declaration of a variable defined elsewhere"]
```

| Statement | Meaning |
|---|---|
| `int g_x;` | Definition (no initializer, zero-initialized) |
| `extern int g_x;` | Forward declaration |
| `extern const int g_y { 1 };` | Definition |
| `extern const int g_y;` | Forward declaration |

> [!warning]
> - To define an uninitialized non-const global, **don't write `extern`** (it would become a forward declaration).
> - **`constexpr` variables can't be forward declared** (the compiler must see the value). You can forward declare one as `const`, which isn't useful.
> - Avoid `extern int g_x { 1 };` (compilers may warn).

> [!tip] Best practice
> Use `extern` only for **variable forward declarations** and **const global definitions**, never for non-const definitions.

**Quiz:** global variables have **global scope**, **static duration**, and **internal or external linkage**.

---

## Why non-const globals are evil (lesson 7.8)

Veterans say "avoid global variables", mostly meaning **non-const** ones.

```mermaid
flowchart TD
    A["Non-const global variable"] --> B["ANY function can change it"]
    B --> C["Program state becomes unpredictable"]
    A --> D["Hard to debug: you must search the whole program"]
    A --> E["Less modular and reusable"]
    A --> F["Initialization order problems"]
```

- **Danger:** `main` sets `g_mode = 1`, calls `doSomething()`, which silently sets it to `2`, so the program behaves unexpectedly.
- Especially avoid globals for important **decision-point** variables.

### Initialization order

| Phase | What happens |
|---|---|
| **Static initialization** | `constexpr` initializers get their values, and uninitialized globals are zero-initialized |
| **Dynamic initialization** | Globals with non-constexpr initializers are initialized |

Within one file, globals are generally initialized **in definition order**, but across files the order is **undefined**. This is the **static initialization order fiasco**.

> [!warning]
> Don't initialize a static-duration object from another static-duration object **in a different translation unit**.

### When globals are acceptable

Only when there's **exactly one** of the thing, **and** it's used **everywhere** (e.g. a **log file** or **random number generator**). `std::cout` and `std::cin` are globals too. "One for now" is not enough (a single-player game may become multiplayer).

### Protecting yourself

| Advice | Example |
|---|---|
| **Prefix or namespace** them | `constants::gravity` |
| **Encapsulate**: keep the variable file-private (`static` or `const`) and give **access functions** | `double getGravity();` |
| **Pass them as arguments** instead of using them inside functions | `instantVelocity(5, constants::gravity)` |

> [!tip] Best practice
> Use **local variables** instead of globals whenever possible.

---

## Inline functions and variables (lesson 7.9)

### Inline expansion

Every function call has **overhead** (saving the return address and registers, setting up parameters, jumping). **Inline expansion** replaces a call with the function's body, which removes the overhead and enables more optimization. But it can **bloat the executable**, so it isn't always faster.

- Best for **short** functions called often (e.g. in loops).
- **Modern compilers decide** what to expand, and do it better than humans.
- Functions defined in **another translation unit** can't be expanded (the compiler can't see the body).

### The `inline` keyword

| Historically | Today |
|---|---|
| A hint to request inline expansion | Means **"multiple definitions are allowed"** (ODR exemption) |

> [!tip] Best practice
> **Don't use `inline` to request expansion.**

An **inline function** can be defined in **multiple translation units** (the linker merges them), if:

- The compiler sees the **full definition** wherever it's used.
- Every definition is **identical** (otherwise undefined behavior).

```cpp
// pi.h
#ifndef PI_H
#define PI_H
inline double pi() { return 3.14159; }
#endif
```

This is how **header-only libraries** work.

**Already implicitly inline:** functions defined inside a class, `constexpr` / `consteval` functions, and function template instantiations.

### Why not make everything inline?

- The definition is **recompiled in every file** that includes it, which slows builds.
- **Any change** forces every includer to recompile.

### Inline variables (C++17)

Variables allowed to be defined in multiple files, under the same rules. `constexpr` **variables are not** implicitly inline (unlike constexpr functions).

> [!tip] Best practice
> Avoid `inline` unless you're defining functions or variables **in a header file** (and they aren't already implicitly inline).

---

## Sharing global constants across files (lesson 7.10)

```mermaid
flowchart TD
    A["Share a constant across files"] --> B["1. constexpr in a header (internal, pre-C++17)"]
    A --> C["2. extern: defined in a .cpp, declared in a header"]
    A --> D["3. inline constexpr in a header (C++17, preferred)"]
```

| Method | How | Pros | Cons |
|---|---|---|---|
| **1. Internal variables** | `constexpr double pi { 3.14159 };` in a namespace in a header (internal linkage by default) | Works before C++17. Usable in constant expressions. | Every including file gets **its own copy**. Changing a value recompiles all includers. |
| **2. External variables** | `extern constexpr` **definitions** in `constants.cpp`, `extern const` **declarations** in the header | One copy. Changing a value recompiles one file. | Declarations and definitions in two files must stay in sync. **Not usable in constant expressions** outside `constants.cpp`. |
| **3. Inline variables** | `inline constexpr double pi { 3.14159 };` in a header | One copy. Usable in constant expressions everywhere. | C++17 only. Changing a value recompiles all includers. |

> [!note] Key insight
> A variable must be **defined** (not just declared) where the compiler sees it to be used in compile-time contexts (e.g. array sizes). That's why `constexpr` variables can't be split between header and source.

> [!tip] Best practice
> With a C++17 compiler, define **`inline constexpr` globals in a header file**.

---

## Static local variables (lesson 7.11)

`static` has several meanings. On a **local** variable it changes the **duration to static**: the variable is created at program start, **keeps its value** across calls, and is destroyed when the program ends. Scope stays **block** scope.

```cpp
void incrementAndPrint()
{
    static int s_value{ 1 };   // initialized ONCE
    ++s_value;
    std::cout << s_value << '\n';
}
// three calls print 2, 3, 4  (without static: 2, 2, 2)
```

- Prefix them with **`s_`**.
- The initializer runs **only the first time** (always initialize them).
- A constexpr initializer is initialized at program start. A non-constexpr one is initialized the first time the definition is reached.

### Uses

| Use | Notes |
|---|---|
| **ID generators** | `static int s_itemID{ 0 }; return s_itemID++;` |
| **Expensive constants** | `const static` locals avoid recreating an expensive object (e.g. read from a database) on every call |

### Don't use them to change flow

```cpp
static bool s_isFirstCall{ true };   // changes the prompt on the first call
```

The function gets **different behavior on each call** and **can't be reused** (its state can't be reset). Better to pass the choice in as a **parameter** (or even a `std::string_view` prompt).

> [!tip] Best practice
> - **`const` static locals are generally fine.**
> - **Avoid non-const static locals.** If you use one, make sure it never needs resetting and doesn't alter program flow.

**Quiz:** `static` on a **global** gives it **internal linkage**. On a **local** it gives it **static duration**.

---

## Scope, duration and linkage summary (lesson 7.12)

| Concept | Options |
|---|---|
| **Scope** | **Block** (locals, parameters) or **global** (globals, functions) |
| **Duration** | **Automatic** (locals, parameters), **static** (globals, static locals) or **dynamic** (`new`) |
| **Linkage** | **None** (locals), **internal** (static globals, const globals, static functions, unnamed namespaces) or **external** (non-static functions, non-const globals, `extern` const, inline const) |

| Type | Example | Scope | Duration | Linkage |
|---|---|---|---|---|
| Local variable | `int x;` | Block | Automatic | None |
| Static local | `static int s_x;` | Block | Static | None |
| Dynamic local | `int* x { new int{} };` | Block | Dynamic | None |
| Function parameter | `void foo(int x)` | Block | Automatic | None |
| Internal non-const global | `static int g_x;` | Global | Static | Internal |
| External non-const global | `int g_x;` | Global | Static | External |
| Inline non-const global (C++17) | `inline int g_x;` | Global | Static | External |
| Internal const global | `constexpr int g_x { 1 };` | Global | Static | Internal |
| External const global | `extern const int g_x { 1 };` | Global | Static | External |
| Inline const global (C++17) | `inline constexpr int g_x { 1 };` | Global | Static | External |

### Forward declarations

| Type | Example | Note |
|---|---|---|
| Function | `void foo(int x);` | Prototype only |
| Non-const variable | `extern int g_x;` | Must be uninitialized |
| Const variable | `extern const int g_x;` | Must be uninitialized |
| Constexpr variable | `extern constexpr int g_x;` | **Not allowed** (declare it as `const` instead) |

**Storage class specifiers** (mostly formal terminology): `extern` (static duration, external linkage), `static` (static duration, internal linkage), `thread_local`, `mutable`. `auto` and `register` are deprecated.

Identifiers with **external** linkage compiled into more than one `.cpp` file cause a **duplicate definition linker error**, except types, templates and inline functions and variables.

---

## Using declarations and directives (lesson 7.13)

`using namespace std;` is common in old textbooks, but **avoid it**.

| Term | Meaning |
|---|---|
| **Qualified name** | Includes a scope: `std::cout`, `::foo` |
| **Unqualified name** | No scope: `cout` |

### The two kinds

| Kind | Syntax | Effect |
|---|---|---|
| **Using-declaration** | `using std::cout;` | Makes **one name** usable unqualified (and prefers it over conflicting names) |
| **Using-directive** | `using namespace std;` | Makes **every name** in the namespace usable unqualified, **without preferring** them over other names |

**Scope:** inside a block, they last until the block ends. In a namespace or at global level, they last **to the end of the file**. They **can't be cancelled or replaced**.

### Why using-directives are dangerous

```mermaid
flowchart TD
    A["using namespace X;"] --> B["Hundreds of names imported, most unused"]
    B --> C["Collisions: error 'ambiguous symbol'"]
    B --> D["A library update adds a name: code stops compiling"]
    B --> E["Worst: a new function is a better match, behavior silently changes"]
    B --> F["Readers can't tell library code from your own"]
```

### Where they are dangerous

> [!warning]
> **Never** use using-statements in **header files** (including inside functions in headers) or **before an `#include`**. Their meaning depends on what has already been declared, so moving one above an include can change which function `print(5)` calls (`print(int)` becomes `print(double)`).

The only safe place is a **`.cpp` file after all the `#include`s**.

> [!tip] Best practice
> - Prefer **explicit qualifiers** (`std::cout`).
> - **Avoid using-directives**, except `using namespace std::literals;` (for the `s` and `sv` suffixes).
> - Using-declarations are OK in `.cpp` files after the includes.
> - Never in headers.

---

## Unnamed and inline namespaces (lesson 7.14, optional)

### Unnamed (anonymous) namespace

```cpp
namespace
{
    void doSomething() { ... }   // usable in this file without a prefix, invisible to other files
}
```

- Its contents behave as if in the **parent namespace**, but have **internal linkage**.
- For functions it's like `static`, but it also works for **types**, and it's easier to apply to many identifiers at once.

> [!tip] Best practice
> **Prefer unnamed namespaces** for content you want to keep local to a translation unit. **Avoid them in header files.**

### Inline namespace

Used for **versioning**. Its contents are treated as part of the parent namespace, but it **doesn't affect linkage**.

```cpp
inline namespace V1 { void doSomething() { /* "V1" */ } }
namespace V2        { void doSomething() { /* "V2" */ } }

V1::doSomething();   // V1
V2::doSomething();   // V2
doSomething();       // the inline version: V1
```

Make the **newer** version `inline` to push everyone to it by default, and old callers can use `V1::` explicitly.

An inline namespace can also **contain an unnamed namespace**, which gives internal linkage and a name you can use.

> [!note]
> A name in an inline namespace behaves like one in the parent namespace, so it **conflicts with a same-named global**.

---

## Chapter 7 summary

| Topic                 | Remember                                                                                |
| --------------------- | --------------------------------------------------------------------------------------- |
| **Blocks**            | `{ }`, no semicolon, nesting level 3 or less                                            |
| **Namespaces**        | Prevent collisions. Use `::`. `::name` means the global one. Never add to `std`.        |
| **Locals**            | Block scope, automatic duration, no linkage, define in the narrowest scope              |
| **Globals**           | Global scope, static duration, zero-initialized, prefix with `g_` or namespace          |
| **Shadowing**         | Avoid it (`-Wshadow`), reach a global with `::name`                                     |
| **Internal linkage**  | `static`, const and constexpr globals, unnamed namespaces                               |
| **External linkage**  | Functions and non-const globals. Forward declare variables with `extern`.               |
| **Non-const globals** | Avoid: unpredictable, hard to debug, initialization order fiasco                        |
| **`inline`**          | Modern meaning: multiple identical definitions allowed. Needed for header definitions.  |
| **Shared constants**  | `inline constexpr` in a header (C++17)                                                  |
| **Static locals**     | Keep their value across calls. Const ones are fine, non-const ones are usually a smell. |
| **Using-statements**  | Prefer `std::`. Never use them in headers or before includes.                           |
| **Unnamed namespace** | Internal linkage for a whole group of identifiers                                       |
| **Inline namespace**  | Versioning                                                                              |