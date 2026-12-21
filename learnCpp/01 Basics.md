## Comments

A **comment** is a note in the source code for programmers. The compiler **ignores** it.
### Two styles

| Style           | Syntax       | Use                                       |
| --------------- | ------------ | ----------------------------------------- |
| **Single-line** | `// text`    | Ignores everything to the end of the line |
| **Multi-line**  | `/* text */` | Ignores everything between the symbols    |

```cpp
std::cout << "Hi\n"; // single-line
/* multi-line
   comment */
```

> [!warning] No nesting
> Multi-line comments **can't be nested**. The comment ends at the **first** `*/`, and the rest causes a compile error.
> ```cpp
> /* outer /* inner */ this is NOT in the comment */
> ```
> Single-line comments inside a multi-line comment are fine.

### What to comment

```mermaid
flowchart TD
    A["Where is the comment?"] --> B["Library / program / function"]
    A --> C["Inside the code"]
    A --> D["Single statement"]
    B --> B1["Describe WHAT it does"]
    C --> C1["Describe HOW it does it"]
    D --> D1["Describe WHY"]
```

| Bad (says *what*) | Good (says *why*) |
|---|---|
| `// Set sight range to 0` | `// Player drank a potion of blindness` |
| `// Calculate the cost` | `// Multiply by 2 because items are bought in pairs` |

Comments are also good for recording **why you chose one approach over another**.

> [!tip] Best practice
> Comment liberally. Write as if for someone who has **no idea** what the code does (that includes you, later).

### Commenting out code

Turning code into a comment **temporarily disables** it.

Use it to:
- skip code that won't compile yet
- disable broken code
- isolate the cause of a bug
- keep old code while you test a replacement

| Editor | Shortcut / menu |
|---|---|
| **VS Code, Zed** | `Ctrl + /` |
| **Visual Studio** | Edit → Advanced → Comment Selection |
| **Code::Blocks** | Edit → Comment |
| **CLion** | `Ctrl + /` (line), `Ctrl + Shift + /` (block) |

> [!tip] Tip
> Use `//` for normal comments, so `/* */` is always free for commenting out code blocks.

---
## Objects and variables

### Data and values

**Data** is any information a computer can move, process or store. Programs are instructions that **manipulate data** to produce a result. A single piece of data is a **value**.

| Value type | Example | Quoting |
|---|---|---|
| **Number** | `5`, `-6.7` | none |
| **Character** | `'H'`, `'$'` | single quotes, one symbol only |
| **Text** | `"Hello"`, `"H"` | double quotes, 0 or more characters |

Values written directly in the source code are **literals**. They are **read-only**, so they can't store changing data.

> [!warning] Quotes matter
> If a character or text value isn't quoted properly, the compiler treats it as C++ code, which almost always causes a compile error.

### Memory: from RAM to objects

```mermaid
flowchart TD
    A["Program runs"] --> B["OS loads it into RAM"]
    B --> C["OS reserves extra RAM for runtime data"]
    C --> D["C++ accesses that memory through objects, not directly"]
    D --> E["Object: a region of storage that holds a value"]
    E --> F{"Does it have a name?"}
    F -->|"Yes"| G["VARIABLE"]
    F -->|"No"| H["Anonymous object"]
```

> [!note] Key insight
> An **object** stores a value in memory. A **variable** is an object with a name (an **identifier**).

You don't need to know *where* an object lives in memory. The compiler handles that.

### Defining a variable

```cpp
int x;       // variable named x, of type int
double width; // variable named width, of type double
```

A **definition statement** tells the compiler you want a variable. For now, define variables **inside functions** such as `main()`.

### Compile time vs runtime

```mermaid
flowchart LR
    A["Compile time"] --> A1["Compiler notes: name = x, type = int"]
    B["Runtime"] --> B1["Memory is allocated for x"]
    B1 --> B2["Object is now created and usable"]
```

**Allocation** is reserving storage for an object. An object is **created** once its storage is reserved.

### Data types

A **data type** decides what kind of value an object can hold. It must be known at **compile time** and can't change without recompiling.

| Type | Holds | Example |
|---|---|---|
| `int` | integers (no fractional part) | `4`, `0`, `-12` |
| `double` | numbers with decimals | `3.14` |

C++ also lets you create custom types.

### Defining multiple variables

```mermaid
flowchart TD
    A["Define several variables"] --> B{"Same type?"}
    B -->|"Yes"| C["int a, b; (allowed)"]
    B -->|"No"| D["Separate statements"]
    C --> E["Still better: one per line, with a comment"]
```

| Code | Result |
|---|---|
| `int a, int b;` | Error (type repeated) |
| `int a, double b;` | Error (mixed types) |
| `int a, b;` | Works |
| `int a;` and `double b;` on separate lines | Recommended |

> [!tip] Best practice
> Define **each variable on its own line**, with a single-line comment saying what it's for.

---
## Variable assignment and initialization

### Assignment

**Assignment** gives a variable a value **after** it has been defined, using the **assignment operator `=`**. By default it **copies** the right-hand value into the left-hand variable (**copy-assignment**).

```cpp
int width;   // define
width = 5;   // assign 5
width = 7;   // assign again: the old value (5) is overwritten
```

A normal variable holds **one value at a time**.

> [!warning] `=` vs `==`
> `=` **assigns** a value. `==` **tests** whether two values are equal. Mixing them up is a very common mistake.

### Initialization

**Initialization** gives a variable a value **at the moment it is created**, so definition and value happen in one statement. The value is the **initial value**, and the syntax is the **initializer**.

```cpp
int width { 5 };   // { 5 } is the initializer, 5 is the initial value
```

| | Initialization | Assignment |
|---|---|---|
| **When** | When the variable is created | After it already exists |
| **Statements** | One (define + value) | Two (define, then assign) |

### Forms of initialization

```cpp
int a;        // default-initialization (no initializer)
int b = 5;    // copy-initialization
int c ( 6 );  // direct-initialization
int d { 7 };  // direct-list-initialization  (preferred)
int e {};     // value-initialization        (preferred)
```

| Form | Syntax | Notes |
|---|---|---|
| **Default** | `int a;` | Usually leaves a **garbage value** |
| **Copy** | `int b = 5;` | Inherited from C. Looks like assignment. |
| **Direct** | `int c ( 6 );` | Looks like a function call |
| **Direct-list** (brace) | `int d { 7 };` | **Preferred.** Works in almost all cases, and braces always mean initialization. |
| **Value** (empty braces) | `int e {};` | **Preferred.** Zero-initializes (value `0` for numbers). |

As of C++17, copy, direct and direct-list initialization behave the same in most cases.

> [!tip] Best practice
> **Prefer direct-list-initialization or value-initialization**, and **initialize variables when you create them**.

### When to use `{ 0 }` vs `{}`

```mermaid
flowchart TD
    A{"Will you use the initial value?"} -->|"Yes"| B["int x { 0 };  (explicit value)"]
    A -->|"No, it'll be replaced right away"| C["int x {};  then  std::cin >> x;"]
```

### Narrowing conversions

**List-initialization refuses to silently lose data.** A conversion that can't safely hold the value is a **narrowing conversion**, and the compiler must produce a diagnostic.

```cpp
int w1 { 4.5 }; // ERROR: narrowing (the .5 would be lost)
int w2 = 4.5;   // compiles, silently becomes 4
int w3 ( 4.5 ); // compiles, silently becomes 4

w1 = 4.5;       // assignment allows narrowing (becomes 4)
```

The restriction applies only to **list-initialization**, not to later assignments.

### Why prefer list-initialization

```mermaid
flowchart LR
    A["List-initialization { }"] --> B["Works in almost all cases (consistent)"]
    A --> C["Blocks narrowing conversions"]
    A --> D["Can initialize with a list of values (later lessons)"]
    A --> E["Braces clearly mean 'initialization'"]
```

### Initializing multiple variables

Each variable needs **its own initializer**.

```cpp
int a = 5, b = 6;   // correct
int a, b = 5;       // WRONG: a is uninitialized!
```

Still best practice: **one variable per line**.

### Instantiation

**Instantiation** means a variable has been **created (allocated) and initialized**. An instantiated object is sometimes called an **instance**.

### Unused variable warnings

Compilers warn about variables that are initialized but never used. With **"treat warnings as errors"** on, the build fails (`-Werror=unused-variable`).

```mermaid
flowchart TD
    A["Unused variable error"] --> B{"Do you need it?"}
    B -->|"No"| C["Remove it, or comment it out"]
    B -->|"Yes, in some programs"| D["Mark it [[maybe_unused]] (C++17)"]
    B -->|"Yes, now"| E["Use it somewhere"]
```

```cpp
[[maybe_unused]] double gravity { 9.8 };   // no warning if unused
```

Use `[[maybe_unused]]` **selectively**, for variables with a legitimate reason to be unused (e.g. a shared list of constants). Otherwise, remove unused variables.

---
## iostream: cout, cin and endl

The **io library** handles input and output. Include it with `#include <iostream>`.

### std::cout (output)

`std::cout` ("character output") prints to the console using the **insertion operator `<<`**. It can print text, numbers and variables, and `<<` can be chained.

```cpp
int x{ 5 };
std::cout << "x is equal to: " << x;   // x is equal to: 5
```

### Newlines

Separate `cout` statements **don't** start new lines. You have to output a newline.

| | `std::endl` | `'\n'` |
|---|---|---|
| Outputs a newline | Yes | Yes |
| Flushes the buffer | **Yes (slow)** | No |
| Recommended | No | **Yes** |

```cpp
std::cout << "x is " << x << '\n';   // conventional
std::cout << "Done!\n";              // inside existing text
```

> [!tip] Best practice
> Output a newline when a line of output is complete, and **prefer `\n` over `std::endl`**.

> [!warning] Use a backslash
> `'\n'` uses a **backslash**. `'/n'` or `' \n'` gives unexpected output (e.g. `12142`).

### Output is buffered

```mermaid
flowchart LR
    A["cout << 'text'"] --> B["Output buffer (fast, collects data)"]
    B -->|"flush (periodically)"| C["Console"]
```

- Buffering batches output, which is faster than sending each request on its own.
- Data still in the buffer is **lost if the program crashes** before a flush.
- `std::endl` forces a flush every time, which is why it's slow. `\n` lets C++ flush by itself.

### std::cin (input)

`std::cin` ("character input") reads from the keyboard using the **extraction operator `>>`**.

```cpp
int x{};
std::cin >> x;              // one value
std::cin >> x >> y;         // two values, separated by whitespace
```

- You don't need `'\n'` after asking for input, because pressing Enter moves the cursor.
- Initialize the variable **before** `cin` overwrites it (best practice).

### Input is buffered too

```mermaid
flowchart LR
    K["Keyboard: 4 5 + Enter"] --> B["Input buffer: 4 5\n"]
    B -->|"cin >> x"| X["x = 4"]
    B -->|"cin >> y (no waiting)"| Y["y = 5"]
```

- Typed characters go to the **end** of the buffer, and the Enter key is stored as `\n`.
- `>>` takes characters from the **front** (FIFO: first in, first out).
- If the buffer already has data, `>>` **doesn't wait** for new input.

### How `>>` works

```mermaid
flowchart TD
    A["cin >> x"] --> B{"cin in a good state?"}
    B -->|"No"| C["Abort: nothing happens"]
    B -->|"Yes"| D["Discard leading whitespace, including leftover \\n"]
    D --> E{"Buffer empty?"}
    E -->|"Yes"| F["Wait for user input"]
    E -->|"No"| G["Extract characters until \\n or an invalid character"]
    F --> G
    G --> H{"Extracted anything?"}
    H -->|"Yes"| I["Success: convert and assign to x"]
    H -->|"No"| J["Failure: x = 0, cin stays failed until cleared"]
```

Characters that weren't extracted (including newlines) stay in the buffer for the next extraction.

**Example with `int x`:**

| User types | Result |
|---|---|
| `5a` | `x = 5`, `a\n` left in buffer |
| `b` | Failure: `x = 0`, later extractions fail |
| (cin already failed) | `x` is unchanged |

### cin vs cout: how to remember

| | `std::cout` | `std::cin` |
|---|---|---|
| Purpose | Output | Input |
| Operator | `<<` | `>>` |
| Arrows point | **to** the console | **from** the keyboard **into** the variable |

`cin` and `cout` always go on the **left** of the operator.


---
## Uninitialized variables and undefined behavior

### Uninitialized variables

C++ does **not** automatically give most variables a starting value. An uninitialized variable holds **garbage**: whatever was already in that memory.

| Term | Meaning |
|---|---|
| **Initialized** | Given a known value **at the point of definition**: `int x { 5 };` |
| **Assignment** | Given a known value **after** definition: `x = 5;` |
| **Uninitialized** | **Not yet** given a known value by any means |

An object that is defined without a value but assigned one later is **no longer uninitialized**. So "initialized" and "uninitialized" aren't strict opposites.

```cpp
int x;                  // uninitialized (default-initialization does nothing here)
std::cout << x << '\n'; // prints garbage; may differ on every run
```

```mermaid
flowchart TD
    A["int x;  (no value given)"] --> B["x gets a memory location"]
    B --> C["Memory still holds leftover data"]
    C --> D["x = garbage value"]
    D --> E["Using x gives unpredictable results"]
```

**Why does C++ allow this?** It's a performance optimization inherited from C. Reading 100,000 values from a file would waste time if every variable were first set to a default and then overwritten.

> [!tip] Best practice
> **Always initialize your variables.** The cost is tiny compared to the benefit. Skip initialization only selectively and intentionally, once you're experienced.

> [!warning] Debug vs release
> Visual Studio fills memory with a preset value in **debug** builds (e.g. `-858993460`) but not in **release** builds. So debug builds can hide uninitialized-variable bugs.

Compilers often **warn or error** when they detect an uninitialized variable (e.g. Visual Studio's C4700). With `-Werror` or `-Wextra`, the example may not compile at all.

> [!note]
> Using uninitialized variables is one of the **most common beginner mistakes** and hard to debug, because the program may work fine if the leftover memory happens to hold something reasonable, such as 0.

### Undefined behavior (UB)

**Undefined behavior** is the result of running code whose behavior the C++ language **doesn't define**. Using an uninitialized variable is the first example.

```mermaid
flowchart TD
    A["Code with undefined behavior"] --> B["Any of these can happen"]
    B --> C["Different result every run"]
    B --> D["Same wrong result every run"]
    B --> E["Sometimes right, sometimes wrong"]
    B --> F["Looks fine, goes wrong later"]
    B --> G["Crashes, now or later"]
    B --> H["Works on one compiler, not another"]
    B --> I["Breaks after an unrelated code change"]
    B --> J["Works exactly as you hoped, for now"]
```

> [!warning] Rule
> Avoid **all** situations that cause undefined behavior.

**"I did X anyway and my program works!"** There are two common reasons:
1. It's undefined behavior that **happens to work for now**. It may break tomorrow, or on another compiler or machine.
2. Your compiler **isn't strictly following the standard**. Turning compiler extensions off helps with this.

### Implementation-defined and unspecified behavior

An **implementation** is a specific compiler plus its standard library. The standard sometimes lets the implementation choose how something behaves.

| Behavior | Who decides | Must be documented? | Example |
|---|---|---|---|
| **Undefined** | Nobody (no rules) | n/a | Using an uninitialized variable |
| **Implementation-defined** | The implementation | **Yes**, and consistent | `sizeof(int)`: usually 4, sometimes 2 |
| **Unspecified** | The implementation | **No** | Evaluation order (lesson 6.1) |

> [!tip] Best practice
> Avoid implementation-defined and unspecified behavior when possible. Your program may break on other compilers, or even on the same compiler with different project settings.

### Quiz answers

- **Uninitialized variable:** a variable that hasn't been given a known value. Avoid using one because it holds garbage, so results are unpredictable and hard to debug.
- **Undefined behavior:** executing code the C++ language doesn't define. The symptoms are any of those listed above, including correct behavior.

### Trick to run the uninitialized example

If your compiler refuses to compile the example, passing `x` to a function that takes `int&` fools it into thinking `x` was assigned. With `-Werror` or `-Wextra`, this trick may still fail, as some readers reported.

---
### Keywords & Naming Identifiers

c++ reserves a set of 92 keywords (C++23)

![[keywords.png]]

#### Identifiers Naming Conventions

>[!context] Rules
>- The identifier <i>can not be a keyword</i>. 
>- The identifier can only be composed of <i>letters </i>(lower or upper case),<i> numbers,</i> and the <i>underscore</i> character. That means the name can not contain symbols (except the underscore) nor whitespace (spaces or tabs).
>- The identifier must <i> begin with a letter </i> (lower or upper case) or an underscore. It can not start with a number.
>- C++ is <i>case sensitive</i>, and thus distinguishes between lower and upper case letters. `nvalue` is different than `nValue` is different than `NVALUE`.

## Identifier naming best practices

### Casing

```mermaid
flowchart TD
    A["Naming an identifier"] --> B{"What is it?"}
    B -->|"Variable or function"| C["Start with a lowercase letter"]
    B -->|"User-defined type (struct, class, enum)"| D["Start with a capital letter"]
    C --> E{"More than one word?"}
    E -->|"No"| F["All lowercase: value"]
    E -->|"Yes"| G["snake_case or camelCase"]
```

| Style | Example | Status |
|---|---|---|
| Single word | `value` | Conventional |
| `snake_case` | `my_variable_name` | Conventional |
| `camelCase` | `myVariableName` | Conventional (used in learncpp) |
| Starts with capital | `Value`, `MyVariableName` | Unconventional |
| All caps | `VALUE` | Unconventional |
| Contains spaces | `my variable name` | **Invalid** |
| Starts with underscore | `_count` | Avoid (reserved for OS, library and compiler) |

> [!tip] Best practice
> In an existing codebase, **match its style**, even if it isn't modern best practice. Use modern conventions in **new** programs.

### Choosing a good name

A name should tell someone who knows nothing about your code **what the value means**, and its units if they're not obvious.

```mermaid
flowchart LR
    A["Short-lived or generic value"] --> B["Short name is fine: i, count"]
    C["Widely accessible or specific value"] --> D["Longer, descriptive name: inseamLengthMm"]
```

| Scope or purpose | Name length |
|---|---|
| Used for only a few statements | Shorter |
| Non-specific (e.g. user input) | Shorter |
| Accessible from anywhere | Longer |
| A specific value | Longer |

Don't overdo it: an overly complex name for a trivial variable hurts readability almost as much as a vague name for an important one.

### Good vs bad names

| Name                                           | Verdict | Why                                   |
| ---------------------------------------------- | ------- | ------------------------------------- |
| `customerCount`, `numApples`, `monstersKilled` | Good    | Clear and descriptive                 |
| `count`, `index`, `i`                          | Okay    | Only if the use is obvious or trivial |
| `ccount`                                       | Bad     | What does the `c` mean?               |
| `data`                                         | Bad     | What kind of data?                    |
| `time`                                         | Bad     | Seconds, minutes or hours?            |
| `minutesElapsed`                               | Okay    | Units are clear                       |
| `userinput1`, `userinput2`                     | Bad     | Too long and hard to tell apart       |
| `_count`                                       | Bad     | Starts with an underscore             |

- **Avoid abbreviations**, except common, unambiguous ones (`num`, `cm`, `idx`).
- If the name is too long, **add a comment** instead of a huge name:

```cpp
// a count of the characters in a piece of text, including whitespace and punctuation
int numChars {};
```

---
## Whitespace and basic formatting

**Whitespace** means spaces, tabs and newlines. C++ uses it in three ways:

```mermaid
flowchart TD
    W["Whitespace in C++"] --> A["1. Separates language elements"]
    W --> B["2. Inside quoted text"]
    W --> C["3. Formatting code"]
    A --> A1["Required, but the amount doesn't matter"]
    B --> B1["Taken literally"]
    C --> C1["Otherwise ignored, so use it for readability"]
```

### 1. Separating elements

Some elements **must** be separated by whitespace (any amount):

```cpp
int x;    // OK
intx;     // error: read as one unknown identifier
```

Newlines also matter in two places:
- A `//` comment **ends at the newline**.
- Preprocessor directives (`#include`) go on **separate lines**.

### 2. Quoted text

| Case | Result |
|---|---|
| `"Hello world!"` vs `"Hello          world!"` | Different output (spaces are literal) |
| A newline inside quotes | **Not allowed** |
| `"Hello "` `"world!"` separated only by whitespace | **Concatenated** into `"Hello world!"` |

### 3. Formatting code

C++ is **whitespace-independent**: it doesn't enforce any formatting style. Statements can be split over several lines, so use whitespace to make code readable and consistent.

### Formatting recommendations

| Topic | Recommendation |
|---|---|
| **Indentation** | Tabs or spaces, it's personal preference. Use **4 spaces** per level (3 is fine too). |
| **Function braces** | Opening brace on its **own line** (learncpp style). Putting it on the same line is also common. |
| **Statements inside braces** | Indent **one level** from the opening brace. |
| **Line length** | Keep to **80 characters** or less. Split long lines at a sensible spot. |
| **Split at an operator** | Put the operator at the **start** of the next line. |
| **Alignment** | Align values and comments, and put blank lines between blocks. |

```cpp
int main()
{
    std::cout << "A really long line, "
        "continued with extra indent\n";

    std::cout << 3 + 4
        + 5 + 6;                       // operator at the start of the line
}
```

> [!tip] Column guide
> Many editors can show a vertical line at column 80. Search your editor's name plus "column guide".

> [!tip] Best practice
> In an existing project, **follow its existing style**. Consistency beats personal preference.

### Automatic formatting

IDEs can reformat a selection or a whole file when formatting gets messy (after pasting code, for example).

| Tool | How |
|---|---|
| **Visual Studio** | Edit → Advanced → Format Document / Format Selection |
| **Code::Blocks** | Right-click → Format use AStyle |
| **clang-format** | External tool, works with most editors (CLion and Zed support it) |

> [!tip] Best practice
> Use **auto-formatting** to keep your style consistent.

### Style guides

A **style guide** is a short, opinionated document of conventions that keeps everyone on a project coding the same way.

- **C++ Core Guidelines** (Stroustrup and Sutter), the one learncpp favors
- Google
- LLVM
- GCC/GNU
---
## Literals and operators

### Literals

A **literal** (literal constant) is a fixed value written directly in the source code, such as `5` or `"Hello world!"`. Its value can never change.

| | Literal | Variable |
|---|---|---|
| **Example** | `5` | `int x { 5 };` |
| **Value can change?** | No | Yes |
| **Where the value lives** | Inside the executable | In memory (RAM) |
| **How it's used** | Printed directly | Fetched from memory first |

```mermaid
flowchart LR
    A["std::cout << 5"] --> B["Value 5 is compiled into the executable"]
    C["std::cout << x"] --> D["Program reads the value from x's memory"]
    B --> E["Both print 5"]
    D --> E
```

A literal is constant because the executable can't be modified once it's created, while memory can be changed at runtime.

### Operators

An **operation** takes input values (**operands**) and produces an output value (the **return value**). The symbol that says which operation to perform is the **operator**.

```mermaid
flowchart LR
    A["2 (operand)"] --> O["+ (operator)"]
    B["3 (operand)"] --> O
    O --> R["5 (return value)"]
```

Operators include arithmetic (`+ - * /`), assignment `=`, insertion `<<`, extraction `>>` and equality `==`. A few are keywords (`new`, `delete`, `throw`). They're written as `operator+`, `operator>>`, and so on.

### Arity: how many operands?

| Arity | Operands | Example |
|---|---|---|
| **Unary** | 1 | `-5` |
| **Binary** | 2 | `3 + 4`, `std::cout << 5` |
| **Ternary** | 3 | conditional operator (only one in C++) |
| **Nullary** | 0 | `throw` (only one in C++) |

Some operators work in more than one form. `operator-` is unary in `-5` and binary in `4 - 3`.

### Chaining operators

The output of one operator can be the input of the next. Arithmetic follows normal math order (**PEMDAS**): Parentheses, Exponents, Multiplication and Division, then Addition and Subtraction.

```mermaid
flowchart LR
    A["2 * 3 + 4"] --> B["2 * 3 = 6"]
    B --> C["6 + 4 = 10"]
```

### Return values and side effects

A **side effect** is an observable effect of an operator or function **beyond its return value**. This is different from the everyday meaning, and it isn't necessarily bad.

| Expression | Return value | Side effect |
|---|---|---|
| `2 + 3` | `5` | none |
| `x = 5` | `x` | assigns 5 to `x` |
| `std::cout << 5` | `std::cout` | prints 5 to the console |

> [!note] Why `=` and `<<` return their left operand
> It lets them be **chained**.
> - `x = y = 5` evaluates as `x = (y = 5)`
> - `std::cout << "Hello " << "world!"` evaluates as `(std::cout << "Hello ") << "world!"`

```mermaid
flowchart LR
    A["std::cout << 'Hello ' << 'world!'"] --> B["(std::cout << 'Hello ') prints Hello and returns std::cout"]
    B --> C["std::cout << 'world!' prints world!"]
```
---
## Expressions

An **expression** is a non-empty sequence of literals, variables, operators and function calls that **calculates a value**. Running it is called **evaluation**, and the value it produces is its **result** (or return value).

```cpp
int a{ 2 };            // literal
int b{ 2 + 3 };        // operator
int c{ (2 * 3) + 4 };  // chained operators
int d{ b };            // variable
int e{ five() };       // function call
```

### How things evaluate

| Term | Evaluates to |
|---|---|
| **Literal** (`2`, `"Hello"`) | its own value |
| **Variable** (`x`) | the value it holds |
| **Operator** (`2 + 3`) | a new value (`5`) |
| **Function call** (`five()`) | the function's return value |

```mermaid
flowchart LR
    A["(2 * 3) + 4"] --> B["2 * 3 = 6"]
    B --> C["6 + 4 = 10"]
    C --> D["Single value: 10"]
```

For operators with side effects, the expression still evaluates to something: `x = 5` evaluates to `x`, and `std::cout << x` evaluates to `std::cout`.

> [!note] Key insight
> Wherever C++ expects a **single value**, you can use a value-producing expression instead. It is evaluated to produce that value.

### Expressions vs statements

An expression has **no semicolon** and **can't be compiled by itself**. It only runs as part of a statement.

```cpp
int x{ 2 + 3 };   // "2 + 3" is the expression; the ; belongs to the statement
```

Syntax: `type identifier { expression };`

### Expression statements

An **expression statement** is an expression followed by a semicolon. Any expression becomes a statement this way:

```cpp
x = 5;    // expression  ->  expression statement
```

```mermaid
flowchart LR
    A["Expression: x = 5"] -->|"add semicolon"| B["Expression statement: x = 5;"]
    B --> C["Evaluated, and the result is discarded"]
```

- The result is **discarded**, which is fine when we only wanted the **side effect** (assigning 5 to `x`).
- **Useless** statements such as `2 * 3;` compile but do nothing. GCC and Clang may warn about them.

### Kinds of expressions

| Term | Meaning | Example `x = 4 + 5` |
|---|---|---|
| **Subexpression** | An expression used as an operand | `x` and `4 + 5` |
| **Full expression** | An expression that isn't a subexpression | `x = 4 + 5` |
| **Compound expression** | Uses 2 or more operators | `x = 4 + 5` (uses `=` and `+`) |

---
