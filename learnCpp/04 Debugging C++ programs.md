## Syntax and semantic errors 

Bugs are easy to make and hard to find. Learning to **find and remove** them is essential, and the skill matters more as programs get more complex. Errors fall into two categories:

```mermaid
flowchart TD
    A["Errors"] --> B["Syntax errors"]
    A --> C["Semantic errors (logic errors)"]
    B --> B1["Invalid grammar: the compiler catches these"]
    C --> C1["Valid grammar, wrong meaning"]
    C1 --> C2["Some caught at compile time"]
    C1 --> C3["Others appear only at runtime"]
```

### Syntax errors

A **syntax error** is a statement that isn't valid according to the **grammar** of C++ (missing semicolons, mismatched parentheses or braces, and so on).

```cpp
int main(            // missing closing parenthesis
{
    int 1x;          // variable name can't start with a number
    std::cout << "Hi"; << x +++ << '\n';   // extra semicolon, and +++ doesn't exist
    return 0         // missing semicolon
}
```

The **compiler detects** them and reports an error or warning. Fix them, recompile, and repeat until none remain.

### Semantic errors

A **semantic error** is an error in **meaning**. The statement is syntactically valid, but it breaks another language rule or **doesn't do what you intended**.

| Kind | Caught when | Examples |
|---|---|---|
| **Compile-time semantic errors** | By the compiler | Undeclared variable, type mismatch |
| **Runtime semantic errors** | Only when the program runs | Crashes, wrong values, wrong behavior |

**Compile-time examples** (the compiler catches these):

```cpp
5 = x;            // x not declared, and you can't assign to 5
return "hello";   // "hello" can't be converted to an int
```

**Runtime examples** (the compiler may not catch these):

| Problem | Code | Result |
|---|---|---|
| **Division by zero** | `a / b` with `b = 0` | Crash, or an odd result |
| **Uninitialized variable** | `int x; std::cout << x;` | Undefined, garbage output |
| **Wrong operator** | `int add(int x, int y) { return x - y; }` | `5 + 3` prints `2`, not `8` |
| **Unreachable code** | `return 0;` followed by more statements | The code after `return` **never runs** |

```cpp
int add(int x, int y)
{
    return x - y;                          // should be x + y
}

std::cout << "5 + 3 = " << add(5, 3);      // prints 2
```

### Syntax vs semantic

| | Syntax error | Semantic error |
|---|---|---|
| **Problem** | Breaks the **grammar** | Wrong **meaning** or behavior |
| **Compiles?** | No | Often **yes** (runtime kind) |
| **Detected by** | The compiler, always | Sometimes the compiler, often only at runtime |
| **Difficulty** | Easy to find | Hard to find in non-trivial programs |

> [!note] Key insight
> A program with a runtime semantic error **can compile and run** and still be wrong. These errors are rarely visible by just reading the code, which is why **debugging techniques** matter. The next lessons cover them (3.2 The debugging process)

## The debugging process 

A program compiles but gives a wrong result, so there's a **semantic error** somewhere.

> [!note] Key insight
> All bugs come from one premise: **something you thought was correct, isn't.** The hard part is figuring out where.

The techniques in this chapter look excessive on small programs, but they're designed for **larger, more complex programs**, where you need them most.

### The 6 steps of debugging

```mermaid
flowchart TD
    A["1. Find the root cause (usually the faulty line)
    "] --> B["2. Understand why it happens"]
    B --> C["3. Determine how to fix it"]
    C --> D["4. Repair the issue"]
    D --> E["5. Retest: is the problem fixed?"]
    E --> F["6. Retest: did the fix create new problems?"]
    E -->|"Not fixed"| A
    F -->|"New problem"| A
```

### Applying it to a program

```cpp
int add(int x, int y)
{
    return x - y;       // bug
}

std::cout << "5 + 3 = " << add(5, 3);   // prints 2, should be 8
```

| Step | In this program |
|---|---|
| **1. Root cause** | The inputs (literals `5` and `3`) are correct, but the output is wrong, so `add()` is wrong. Its only statement is the `return`, so that's the culprit. |
| **2. Understand** | The wrong operator is used (`-` instead of `+`) |
| **3. Fix** | Change `operator-` to `operator+` |
| **4. Repair** | Edit the code and recompile |
| **5. Retest** | The program now prints `8` |
| **6. Retest again** | Nothing else broke (enough for such a simple program) |

```mermaid
flowchart LR
    A["Wrong output: 2"] --> B["Inputs correct, so the bug is inside add()"]
    B --> C["return x - y"]
    C --> D["Change to x + y"]
    D --> E["Output: 8"]
```
## A strategy for debugging 

Most debugging time goes into **finding** the error. Fixing it and checking the fix are usually trivial by comparison.

```mermaid
flowchart TD
    A["Problem noticed"] --> B{"Can you spot it by inspecting the code?"}
    B -->|"Yes"| C["Fix it"]
    B -->|"No"| D["Run the program and gather information"]
    D --> E["1. Reproduce the problem"]
    E --> F["2. Run it and narrow down where the problem is"]
    F --> G{"Found it?"}
    G -->|"No"| F
    G -->|"Yes"| C
```

### 1. Finding problems by code inspection

The nature of the error often points to **where** the bug is.

```cpp
int main()
{
    getNames();    // ask the user for names
    sortNames();   // sort alphabetically
    printNames();  // print the sorted list
}
```

If the names print in **reverse** order, the problem is probably in `sortNames()`.

**Why inspection gets harder as programs grow:**

| Reason | Meaning |
|---|---|
| **More code** | Reading thousands of lines is slow and boring |
| **More complex code** | More places for things to go wrong |
| **Few clues** | A program that outputs **nothing** gives you no lead |
| **Bad assumptions** | You make the same wrong assumption while reading, so you don't notice the bug |

### 2. Finding problems by running the program

Watch the program's behavior as it runs and diagnose from that.

**Step 1: Reproduce the problem.** Make it appear **consistently**. You can't diagnose what you can't observe (like an ice dispenser that "doesn't work" whenever you look at it).

- If it only happens in certain circumstances (certain input, certain computers), write **reproduction steps**: a clear, precise list that reliably triggers the issue.
- 100% reproducible is ideal. Less is okay. A problem that occurs 50% of the time just takes twice as long to diagnose.

**Step 2: Home in on the problem.** The bug must be somewhere **between the start of the program and the first incorrect symptom you can observe**. Code after that symptom is ruled out.

### The hi-lo analogy

Guessing a number from 1 to 10 doesn't require trying every number. Each answer ("too low" or "too high") narrows the range. Debugging works the same way.

```mermaid
flowchart LR
    S["Program start"] --> P["Check point in the code"]
    P --> E["First visible symptom"]
    P -->|"Problem NOT yet happened (too low)"| L["The bug is LATER in the code"]
    P -->|"Wrong behavior already visible (too high)"| H["The bug is EARLIER in the code"]
```

| Observation at a point in the code | hi-lo equivalent | Conclusion |
|---|---|---|
| You can **prove the problem hasn't happened yet** (e.g. it hasn't crashed yet) | "Too low" | The bug is **later** |
| You can **see incorrect behavior** (e.g. `x` is already `8`, not `2`) | "Too high" | The bug is **earlier** |
| You can **rule out a whole section** without learning whether the bug is before or after | (no equivalent) | Skip that section |

**Starting guess:** whatever made you notice the problem usually suggests where to look. If a file isn't being written, start in the code that writes to files.

> [!note] Key insight
> Keep narrowing. When you've excluded everything else, whatever is left **must** be causing the problem. Any bad assumptions you made get exposed along the way. Then you only have to understand *why*.

## Basic debugging tactics 

Three manual tactics for making the "guesses" from lesson 3.3.

```mermaid
flowchart TD
    A["Bug somewhere in the program"] --> B["Tactic 1: comment out code"]
    A --> C["Tactic 2: validate code flow"]
    A --> D["Tactic 3: print values"]
    B --> E["Shrinks the code you must search"]
    C --> F["Shows which functions run, and how often"]
    D --> G["Shows where a value goes wrong"]
```

### Tactic 1: comment out code

Comment out code you suspect is **unrelated**, then check whether the problem changes.

```cpp
getNames();
// doMaintenance();   // commented out as a test
sortNames();
printNames();
```

| Result after commenting out | Meaning |
|---|---|
| **Problem goes away** | The commented-out code is the cause, so focus there |
| **Problem unchanged** (most likely) | That code is probably not at fault, so exclude it from the search |
| **Problem changes into a different one** | Other code depends on it. Uncomment it and try another approach. |

> [!warning]
> **Remember what you commented out** and restore it. Forgetting one fixes one bug but creates another. A version control system (`git diff`) helps you spot leftover debug changes.

> [!tip]
> A header-only library like **dbg** lets you leave debug statements in and compile them out in release mode.

### Tactic 2: validate code flow

If a function is called too many times, too few times, or never, print its name at the top of each function.

```cpp
int getValue()
{
std::cerr << "getValue() called\n";   // unindented so it's easy to find and remove
    return 4;
}
```

> [!tip] Use `std::cerr`, not `std::cout`, for debug output
> | | `std::cout` | `std::cerr` |
> |---|---|---|
> | **Buffered?** | Yes, so output can be delayed | **No**, appears immediately |
> | **If the program crashes right after** | The text may never appear, which misleads you | The text appears, which is accurate |
>
> `std::cerr` also marks the text as diagnostic, not normal output.

> [!tip]
> Don't indent temporary debug lines. It makes them easy to find later. If you use **clang-format**, wrap them in `// clang-format off` and `// clang-format on`.

**Example:** the program prints `1` instead of `4`.

```cpp
std::cout << getValue << '\n';     // bug: missing ()
```

The output was `main() called` then `1`, and `getValue() called` **never appeared**, so the function was never called. Fix: `getValue()`.

### Tactic 3: print values

Print variables, parameters and expressions to find where a value goes wrong.

```mermaid
flowchart LR
    A["Print x and y in main(): both correct"] --> B["Print z: wrong"]
    B --> C["The bug is between them, so suspect add()"]
    C --> D["Print x and y inside add(): y is 5, not 3"]
    D --> E["The call passed a wrong argument"]
```

```cpp
int z{ add(x, 5) };    // bug: should be add(x, y)
```

**Second example:** the user enters `4` but `main`'s `x` becomes `3`.

| Checkpoint | Value |
|---|---|
| Inside `getUserInput()`, after `cin` | `x = 4` (correct) |
| In `main()`, after the return | `x = 3` (wrong) |

The bug is between them, in the **return statement** (`return --x;`). Changing it to `return x;` fixes it.

> [!note]
> You can pin down the faulty line **without understanding what `--` does**. The debugging technique does the work.

### Why print debugging isn't great

- Clutters your code
- Clutters your program's output
- Needs code changes to add and remove, which can introduce new bugs
- Must be removed afterwards, so it isn't reusable

---

## More debugging tactics 
Ways to reduce those drawbacks.

### Conditionalize debug code with the preprocessor

When you’re done with the debugging statement, you’ll either need to remove them, or comment them out. Then if you want them again later, you’ll have to add them back, or uncomment them.

One way to make it easier to disable and enable debugging throughout your program is to make your debugging statements conditional using preprocessor directives:

```cpp
#define ENABLE_DEBUG     // comment this out to disable all debug output

int getUserInput()
{
#ifdef ENABLE_DEBUG
std::cerr << "getUserInput() called\n";
#endif
    ...
}
```

```mermaid
flowchart LR
    A["#define ENABLE_DEBUG"] --> B["#ifdef blocks are compiled: debug output on"]
    C["#define commented out"] --> D["#ifdef blocks are skipped: debug output off"]
```

| Pros | Cons |
|---|---|
| Debug code is **reusable**, with no removing and re-adding | **More code clutter** |
| Toggled from **one place** | A typo (e.g. misspelling `DEBUG`) or a missing header include can **silently disable** debugging |

In a **multi-file** program, put the `#define` in a **header** included by all code files.

### Use a logger

A **log** is a sequential, usually time-stamped record of events. Writing one is **logging**, and it usually goes to a **log file**.

| Advantage |
|---|
| Debug info is **separate** from your program's normal output |
| Log files can be **sent to others** for diagnosis |
| Most loggers can **turn logging off** without `#ifdef` clutter |

- `std::clog` exists for logging, but it writes to the **same stream as `std::cerr`** by default, so a **third-party logger** is usually better.
- Example with **plog** (header-only):

```cpp
#include <plog/Log.h>
#include <plog/Initializers/RollingFileInitializer.h>

int main()
{
    plog::init(plog::debug, "Logfile.txt");   // initialize the logger
    PLOGD << "main() called";                 // write to the log like cout
}
```

Log output:

```
2018-12-26 20:03:33.295 DEBUG [4752] [main@19] main() called
```

Turn logging off by changing the init level: `plog::init(plog::none, "Logfile.txt");`

> [!tip]
> For larger or performance-sensitive projects, consider **spdlog**.
> The lesson doesn't use plog later, so you don't need to learn it.

### Summary

| Tactic | Use it to |
|---|---|
| **Comment out code** | Exclude unrelated code from the search |
| **Print function names** (`std::cerr`) | Check which functions run and how often |
| **Print values** (`std::cerr`) | Find where a value goes wrong |
| **`#ifdef ENABLE_DEBUG`** | Toggle debug output without deleting it |
| **Logger** | Keep debug info out of normal output and in a reusable log file |

---
3.6
