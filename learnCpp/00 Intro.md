>[!concept]+ CPU
> - CPU Process instructions in machine language(instruction set).
> - each family (instruction set Architecture) of compatible CPU's (x86 , arm64) has its own machine language.

```mermaid

graph TD
    A[Assembly Lang] --> assembler -->C[Machine lang]
```
>[!Rose]+  LOW LEVEL
>- Assembly language (mov , al) supports decimal & hexadecimal.
>- Registers are accessed by name 
>- diff assembly lang supports diff instructions set , use diff naming conventions etc
>- Machine , Assembly => are low-level  languages and programs here are not portable .

```mermaid

graph TD
    A[High-Level Lang] --> compiler/interpreter -->C[Machine lang]

```
>[!lavendar]+  Compiler
> - <b><span style="color: #45345f;">Compiler</span></b> source code of one language is translated to another language.
 > - compiler creates a executable file which contains its assembly lang in it 
 >to run exec fie it doesn't need compiler  to be installed .

>[!peach]+ Interpreter 
>- <b><span style="color: CB7087;">Interpreter</span></b>  tends to be more flexible than compiler , but can less efficient when running programs.
>- The program needs to be interpreted each time the program is run.
>- Interpreter needs to be installed on every machine.

>[!concept]+ C
> - C - 1972 , <b><span style="color: CB7087;">Dennies Ritchie</span></b> at Bell Telephone lab. 
 >    - <b>Primary goal</b> to produce a minimalist lang that was easy to :
 >                                                    - compile
>                                                     - efficient memory access
 >                                                    - produce efficient code
>                                                     - self -contained                           
 > >[!example] self-contained
> >means u don't need gcc everytime to execute a file.
>
>- compile  => **gcc main.cpp -o main** (generates exe file)
>- execute -> **./main**
>
>- C gave lot of control and allowed dev to run on diff platforms
>- flexible and efficient  until 1973 , portable unlike assembly lang , allows unix to be recompiled.
>- 1983 ANSI C / C89
>- 1990 ISO adopted C89  and made C90 compilers eventually became ANSI C/C90.
>- 1999 ISO C99

>[!Rose] C++
>C++ - developed by <b><span style="color: 774D78;"> Bjarne Stroustrup</span></b> at Bell Labs 1999.
>- oops
>- 1998 (Standardized by ISO) ensuring c++ behaves consistently across diff computers and platforms
>- minor update 2002 (C++ 03)
>- major update ( c++11 , c++14 , c++17 , c++20 , c++23)
>- c++11 added many features
>- excels in high performance & precise control over memory
>- have more 3rd party libraries
>
> <b>FEATURES</b>
>    - Video Games.
>    - Real-time systems (e.g. for transportation, manufacturing, etc…)
>    - High-performance financial applications (e.g. high frequency trading)
>   - Graphical applications and simulations
>   - Productivity / office applications
>   - Embedded software
>   - Audio and video processing
>   - Artificial intelligence and neural networks

```mermaid
flowchart TD
    S1["Define"]
    S2["Design"]
    S3["Write a program"]
    S4["Compile the program"]
    S5["Link object files"]
    S6["Test program"]
    S7["Debug"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6
    S6 --> S7
    S7 --> S4
```

>[!concept]+ C++ Compiler
> - Checks rules of C++ else aborts.
> -  Transmits c++ code with machine lang.

>[!example] Note
> object files has .obj/.o

>[!peach] Linker
>combines all the object files &    the desired output file . If errors occur it aborts.
> - reads the obj file & validate.
> - ensure cross-dependencies are resolved properties. If errors occur it aborts.
> - links one/more library files.

```mermaid
flowchart TD
    S1[".cpp"]
    S2[".obj"]
    S3["linker"]
    S4["exec file"]
    
    S1--> S2 --> S3 --> S4  
```

>[!warning]+ C++ Problems on IDE
> 
>  - Try uninstalling the IDE (assuming it installed in the first place),
>  - Reboot your machine .
>  - Disable your antivirus or anti-malware temporarily, and try the installation again.

---
### Your program runs but console window flashes and closes immediately

>[!Tip] Fix
>You run a C++ program from an IDE, a console window flashes open, prints your output, and closes before you can read it. The fix is to make the <b><span style="color: 2F4A63;">program wait</span> </b>for you to press Enter before it ends.

```cpp
#include <iostream>
#include <limits>

int main()
{
    std::cout << "Hello, world!\n";

    std::cin.clear();
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
    std::cin.get();

    return 0;
}
```

#### Step 1:
```cpp
#include <iostream>
#include <limits>
```

> [!Rose]+ includes
>-  `<iostream>` gives you std::cin and std::cout for input and output.
> - `<limits>` gives you std::numeric_limits, which is used in the next step.

#### step 2:
```cpp
std::cin.clear();
std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
//Throw away up to an unlimited number of characters, but stop as soon as you've thrown away a `\n`."
std::cin.get(); // reads only 1 character
```

>[!Lavender]+ includes
>1. **`std::cin.clear()`** resets any error state on the input stream. 
>  - If an earlier input failed (for example, you typed letters when the program expected a number), `cin` stops working until you clear the error.
>  
>2. **`std::cin.ignore(..., '\n')`** throws away any leftover characters in the input buffer, up to and including the next newline.
When you type something and press Enter, the Enter keypress (`\n`) can stay in the buffer. Without this line, the next step would read that leftover character and return immediately, so the window would still close. `std::numeric_limits<std::streamsize>::max()` is just a way of saying "discard as many characters as necessary."
>3. **`std::cin.get()`** reads one character and waits until you press a key, so the program pauses here.
Because it reads from the keyboard, it holds the console window open until you press Enter.


> [!example]+ Example
> <b>Case 1:</b>  the buffer is empty, so you press Enter twice
> This happens when the program took no earlier input, or used `getline` (which consumes the newline).
> 
> **Buffer:** `(empty)`
>
> | Step | What happens | Buffer after |
> |---|---|---|
> | Line A runs | Nothing to discard, so it **waits** for you | `(empty)` |
> | You press **Enter #1** | `\n` enters the buffer; `ignore` discards it and stops | `(empty)` |
> | Line B runs | Nothing to read, so it **waits** for you | `(empty)` |
> | You press **Enter #2** | `get()` reads the `\n` and the program ends | `(empty)` |
>
> **Result:** 2 Enters.

> [!example]+ Case 2: a leftover `\n` is in the buffer, so you press Enter once
> This happens when the program used `std::cin >> x` earlier. You typed `5` and pressed Enter, and `>>` read the `5` but left the `\n` behind.
>
> **Buffer:** `\n`
>
> | Step | What happens | Buffer after |
> |---|---|---|
> | Line A runs | Finds the leftover `\n`, discards it, and stops **without waiting** | `(empty)` |
> | Line B runs | Nothing to read, so it **waits** for you | `(empty)` |
> | You press **Enter #1** | `get()` reads the `\n` and the program ends | `(empty)` |
>
> **Result:** 1 Enter.


>[!tip]
>**Why not `system("pause")`?**
>
`system("pause")` is a common suggestion, but it only works on Windows, because it runs the Windows `pause` command. It's also slow and not portable, so the text recommends avoiding it. The `cin` approach is standard C++ and works on any operating system.
**The last paragraph: antivirus**
If no console window opens at all, the problem isn't your code. Antivirus or anti-malware software can block newly compiled programs, because unknown executables look suspicious to it. The suggested fixes are to temporarily turn off the scanner or, better, add your project folder to its exclusion list.

---
### Diff between compile , build , rebuild , clean and run/start

> [!concept] Compilation caching
> - Each code file is compiled into an **object file**, then the object files are **linked** into an executable.
> - The IDE may **cache** (save) object files on disk.
> - On the next build, **unchanged files are not recompiled**, and their cached object files are reused.
> - **Result:** faster compile times, at the cost of a little disk space.

> [!concept] IDE build options
> - **Build:** compiles modified files, then links. Does nothing if nothing changed.
> - **Clean:** removes all cached objects and executables.
> - **Rebuild:** Clean, then Build.
> - **Compile:** recompiles one file only. No linking, no executable.
> - **Run/Start:** runs the last built executable. Some IDEs build first, others don't.
>
> To "compile" a program, we usually choose **Build** or **Run**.

>[!note]-
> <b><span style="color:#802C62;">Compile</span></b>
Compile turns **one** code file (like `main.cpp`) into an object file. That's all it does. It doesn't link and doesn't make an executable, so there's nothing to run afterward.
It always recompiles that file, even if a cached object file exists.
>
Use it to **check one file for errors** quickly, without building the whole project.
>
**Example:** your project has `main.cpp` and `math.cpp`. If you click **Compile** while `math.cpp` is open, only `math.cpp` becomes `math.o`. No `.exe` is created.## Run/Start
>
> <b><span style="color:#802C62;">Run/Start</span></b>
**Run/Start** just **launches the executable** (the `.exe`) that already exists from an earlier build. It doesn't compile or link anything itself.
>
There's a catch. Say you changed your code but didn't build it:-
**Visual Studio** builds first and then runs, so you get your latest code.
>- **Code::Blocks** just runs the old executable, so you'd see the **old behavior** and think your changes didn't work.

---

## Build configurations

A **build configuration** (or build target) is a set of project settings that tells the IDE how to build your project: the executable's name, where to look for files, whether to keep debug info, and how much to optimize. **Leave the defaults alone** unless you have a reason to change them.

```mermaid
flowchart TD
    P["New project"] --> IDE["IDE creates 2 configurations"]
    IDE --> D["Debug (default)"]
    IDE --> R["Release"]
    D --> D1["No optimization"]
    D --> D2["Includes debug info"]
    D --> D3["Larger and slower, easy to debug"]
    R --> R1["Optimized for size and speed"]
    R --> R2["No debug info"]
    R --> R3["Smaller and faster, hard to debug"]
```

### Debug vs Release

| | Debug | Release |
|---|---|---|
| **Purpose** | Writing and debugging | Shipping and performance testing |
| **Optimization** | Off | On |
| **Debug info** | Included | Removed |
| **Size / speed** | Larger, slower | Smaller, faster |
| **Hello World size (Visual Studio)** | 65 KB | 12 KB |

### Which one should I use?

```mermaid
flowchart TD
    A{"What are you doing?"}
    A -->|"Writing / fixing code"| B["Use Debug"]
    A -->|"Releasing to others"| C["Use Release"]
    A -->|"Testing performance"| C
```

> [!tip] Best practice
> Use **Debug** while developing. Switch to **Release** when you release the program or test its performance.

### Platforms (some IDEs)

Visual Studio also makes separate configurations per platform:

```mermaid
flowchart LR
    VS["Visual Studio"] --> X86["x86 (32-bit)"]
    VS --> X64["x64 (64-bit)"]
    X86 --> C1["Debug + Release"]
    X64 --> C2["Debug + Release"]
```

You can create custom configurations, but you'll rarely need to unless you want to compare builds made with different compiler settings.

---
## Compiler extensions

The **C++ standard** defines the rules of the language, and compilers mostly follow them. But many compilers also add their own non-standard features, called **compiler extensions**. They exist for compatibility with other languages (e.g. C99) or for historical reasons.

```mermaid
flowchart TD
    S["C++ Standard (official rules)"] --> C["Compiler"]
    C --> E["+ Compiler extensions (extra, non-standard features)"]
    E --> Q{"Does your code use an extension?"}
    Q -->|"No"| OK["Portable: works on any compiler"]
    Q -->|"Yes"| BAD["Non-standard: may fail or misbehave on other compilers"]
```

### Why extensions are a problem

```mermaid
flowchart LR
    A["Extensions are often ON by default"] --> B["Non-standard code compiles without errors"]
    B --> C["Learner thinks it is standard C++"]
    C --> D["Bad habits and code that breaks elsewhere"]
```


> [!tip] Best practice
> **Disable compiler extensions.** They are never necessary, and turning them off keeps your code standard-compliant and portable to any system.

### How to turn them off

| Setup             | How                                                                              |     |
| ----------------- | -------------------------------------------------------------------------------- | --- |
| **CMake**         | `set(CMAKE_CXX_EXTENSIONS OFF)`                                                  |     |
| **GCC / Clang**   | use `-std=c++23` instead of `-std=gnu++23`                                       |     |
| **Visual Studio** | Project Properties → C/C++ → Language → **Conformance mode: Yes (/permissive-)** |     |

---

## Warnings and errors (diagnostics)

The compiler checks that your code follows the C++ rules (assuming compiler extensions are off). Code that definitively breaks the rules is **ill-formed**. When the compiler finds a problem, it emits a **diagnostic message** (a "diagnostic" for short).

The C++ standard doesn't say how diagnostics should be worded or categorized, but compilers conventionally use two kinds:

```mermaid
flowchart TD
    I["Compiler finds an issue"] --> D["Emits a diagnostic message"]
    D --> T{"How serious?"}
    T -->|"Cannot proceed or too serious"| E["ERROR: compilation halts, no executable"]
    T -->|"Suspicious but not blocking"| W["WARNING: issue ignored, compilation continues"]
```

### Error vs Warning

| | Error | Warning |
|---|---|---|
| **Compilation** | Halts | Continues |
| **Other names** | compilation / compiler / compile error | none |
| **Meaning** | Rule broken, or compiler can't continue | Code is legal but may be wrong |
| **What to do** | Must fix | Fix it, or rewrite the code so it no longer triggers |

> [!note] Key insight
> The **compiler decides** whether a non-blocking issue is a warning or an error. For the same issue, one compiler may give an **error** and another a **warning**.

### Reading a diagnostic message

A message typically contains:

- the **filename**
- the **line number**
- text saying what was **expected** and what was **found**

The real mistake may be **on that line or on a line before it**.

### The fix loop

```mermaid
flowchart LR
    A["Read the diagnostic"] --> B["Find the file and line"]
    B --> C["Fix the issue"]
    C --> D["Compile again"]
    D --> E{"Diagnostic gone?"}
    E -->|"No"| A
    E -->|"Yes"| F["Done"]
```

### Suppressing a warning (rare)

C++ has no official way to turn off a specific warning. Some compilers (Visual Studio, GCC) offer non-portable `#pragma` directives to disable warnings temporarily.

> [!tip] Best practice
> **Don't let warnings pile up.** Resolve them as you meet them, as if they were errors. Otherwise a warning about a serious problem can get lost among harmless ones.

### Linker diagnostics

The **linker** can also produce errors, if a problem happens during linking that it can't resolve.

```mermaid
flowchart LR
    S["Source files"] -->|"Compiler"| O["Object files"]
    O -->|"Linker"| X["Executable"]
    S -.->|"compile errors / warnings"| CE["Compiler diagnostics"]
    O -.->|"link errors"| LE["Linker diagnostics"]
```

## Increasing warning levels

By default, compilers only warn about the most obvious issues. You can make the compiler more assertive, and you should.

> [!tip] Best practice
> **Turn your warning levels up**, especially while learning. The extra diagnostics help you catch mistakes that could make your program malfunction.

```mermaid
flowchart LR
    A["Default warnings: only obvious issues"] -->|"Raise warning level"| B["More warnings: catches subtle mistakes"]
    B --> C["Fewer bugs while learning"]
```


> [!warning] Visual Studio
> Don't choose **EnableAllWarnings (/Wall)**. You'll be buried in warnings from the C++ standard library.

### Visual Studio 2019 or newer: enable signed/unsigned warnings

These are off by default, but they're useful.

look for implementation in `c0.11`

---
## Treat warnings as errors

You can make the compiler **halt on any warning**, as if it were an error. This forces you to fix every warning.

> [!tip] Best practice
> **Enable "Treat warnings as errors".** It enforces fixing all warnings, which most of us lack the self-discipline to do on our own.

---
## Choosing a language standard

C++ has many versions (C++11, 14, 17, 20, 23, ...). The compiler picks a **default**, which is often old (many default to **C++14**), so you usually have to **configure a newer one yourself**.

```mermaid
flowchart LR
    A["Compiler default (often C++14)"] -->|"You configure"| B["Newer standard (C++17 / 20 / 23)"]
    B --> C["Access to newer features"]
```

### Standards at a glance

| Conventional name | Published | Development name |
|---|---|---|
| C++11 | 2011 | C++0x |
| C++14 | 2014 | C++1y |
| C++17 | 2017 | C++1z |
| C++20 | 2020 | C++2a |
| C++23 | 2024 (finalized 2023) | C++2b |
| C++26 | TBD | C++2c |

The name comes from the planned publication year. Before the year is known, a **development name** is used.

### Which one should I pick?

```mermaid
flowchart TD
    A{"What are you doing?"} -->|"Learning / personal projects"| B["Latest finalized standard (little downside)"]
    A -->|"Professional work"| C["1 or 2 versions behind the latest"]
    C --> D["Compiler bugs are fixed and best practices are understood"]
    B --> E["learncpp targets C++17, but latest is recommended"]
```

> [!tip] Experimental support
> Compilers may offer **preview** support for the *upcoming* standard (e.g. `-std=c++2c`). It is incomplete and possibly buggy.

> [!warning] Reminder
> When you change the language standard (or any setting), apply it to **all build configurations** (Debug and Release).

### Code doesn't compile? Two likely causes

```mermaid
flowchart TD
    A["Code should compile but doesn't"] --> B["1. Language standard too old"]
    A --> C["2. Compiler has missing or buggy support for the feature"]
    B --> D["Select a newer standard, then verify it in lesson 0.13"]
    C --> E["Upgrade the compiler, or switch compilers, or use different features"]
```

Check which features your compiler supports on **cppreference.com** under *Compiler Support*.

---

## Build or runtime issues (checking your language standard)
#### program to validate that your compiler is using the language standard you expect.

```cpp
// This program prints the C++ language standard your compiler is currently using
// Freely redistributable, courtesy of learncpp.com (https://www.learncpp.com/cpp-tutorial/what-language-standard-is-my-compiler-using/)

#include <iostream>

const int numStandards = 7;
// The C++26 stdCode is a placeholder since the exact code won't be determined until the standard is finalized
const long stdCode[numStandards] = { 199711L, 201103L, 201402L, 201703L, 202002L, 202302L, 202612L};
const char* stdName[numStandards] = { "Pre-C++11", "C++11", "C++14", "C++17", "C++20", "C++23", "C++26" };

long getCPPStandard()
{
    // Visual Studio is non-conforming in support for __cplusplus (unless you set a specific compiler flag, which you probably haven't)
    // In Visual Studio 2015 or newer we can use _MSVC_LANG instead
    // See https://devblogs.microsoft.com/cppblog/msvc-now-correctly-reports-__cplusplus/
#if defined (_MSVC_LANG)
    return _MSVC_LANG;
#elif defined (_MSC_VER)
    // If we're using an older version of Visual Studio, bail out
    return -1;
#else
    // __cplusplus is the intended way to query the language standard code (as defined by the language standards)
    return __cplusplus;
#endif
}

int main()
{
    long standard = getCPPStandard();

    if (standard == -1)
    {
        std::cout << "Error: Unable to determine your language standard.  Sorry.\n";
        return 0;
    }

    for (int i = 0; i < numStandards; ++i)
    {
        // If the reported version is one of the finalized standard codes
        // then we know exactly what version the compiler is running
        if (standard == stdCode[i])
        {
            std::cout << "Your compiler is using " << stdName[i]
                << " (language standard code " << standard << "L)\n";
            break;
        }

        // If the reported version is between two finalized standard codes,
        // this must be a preview / experimental support for the next upcoming version.
        if (standard < stdCode[i])
        {
            std::cout << "Your compiler is using a preview/pre-release of " << stdName[i]
                << " (language standard code " << standard << "L)\n";
            break;
        }
    }

    return 0;
}
```

### Build error (the program won't compile)

Your project is probably set up incorrectly.

### Program runs but the output is wrong

```mermaid
flowchart TD
    A["Program output"] --> B{"What does it print?"}
    B -->|"Error: Unable to determine your language standard"| C["Your compiler may be non-conforming"]
    C --> C1["Popular compiler? Leave a comment with its name and version"]
    B -->|"A different standard than expected"| D["Settings problem"]
    B -->|"The expected standard"| E["Setup is correct"]
```
### If it prints a different standard than you expected

| Check | What to do |
|---|---|
| **IDE settings** | Make sure the compiler is set to the standard you want (see lesson 0.12). Check for **typos or formatting errors** in the flag. |
| **Per-project settings** | Some compilers need the standard set for **each project**, not globally. If you just created a new project, set it again. |
| **Wrong config file** | Your IDE or compiler may **not be reading the file you're editing** (reported with VS Code). Check your IDE or compiler documentation. |

> [!note] Tip
> In the compiler's command, the standard is passed as a flag such as `-std=c++23`. If you changed the setting and the output didn't change, the flag probably isn't reaching the compiler.

### Q: Should I go back a version if my compiler uses a preview/pre-release standard?

> [!tip] Answer
> **Not necessary** if you are just learning. Be aware that some features from the upcoming standard may be **missing, incomplete, buggy, or may change slightly**.

---
