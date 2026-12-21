```
## Bash fundamentals

Shebang

Variables

Environment variables

Quoting

Command substitution

Arrays

Loops

Conditionals

File tests

Arithmetic operations
----------------------------------------------------------------------
## Intermediate Bash

11. Parameter expansion
    
12. Array expansion
    
13. Exit codes
    
14. Command grouping
    
15. Redirection
    
16. Globbing
-----------------------------------------------------------------------
### Linux commands

17. `cp`
    
18. `rsync`
    
19. `mkdir`
    
20. `find`
    
21. `chmod`    
```

### Loops
#### FOR
```bash
for i in 1 2 3 4 5
do
    echo $i
done
```
or
```bash
for ((i=1; i<=5; i++))
do
    echo $i
done
```

#### While
```bash
for ((i=1; i<=5; i++))
do
    echo $i
done
```

#### util
```bash
i=1

until [ $i -gt 5 ]
do
    echo $i
    ((i++))
done
```

### diff
| Syntax  | What it is                  | Main use                         |
| ------- | --------------------------- | -------------------------------- |
| `[ ]`   | `test` command              | Basic conditions                 |
| `[[ ]]` | Bash conditional expression | Safer/modern conditions          |
| `(( ))` | Arithmetic evaluation       | Math/numbers                     |
| `( )`   | Subshell                    | Run commands in a separate shell |
```bash
if [ "$age" -ge 18 ]; then
    echo "Adult"
fi

if [[ $name == "Sathwika" ]]; then
    echo "Hello"
fi

a=10
b=20

if (( a < b )); then
    echo "a is smaller"
fi

(
    cd /tmp
    echo "Inside subshell"
)

echo "Back to original directory"

```

### Write other lang in bash
```bash
#!/bin/bash

echo "Running Python..."

python3 script.py
```

```bash
#!/bin/bash

python3 <<EOF
print("Hello from Python")
x = 10
print(x * 2)
EOF
```

```bash
#!/bin/bash

javac Main.java
java Main
```

```bash
#!/bin/bash

g++ main.cpp -o main
./main
```

### File Test Operators

| Operator | Checks whether...               | Example              |
| -------- | ------------------------------- | -------------------- |
| `-f`     | regular file exists             | `[[ -f file.txt ]]`  |
| `-d`     | directory exists                | `[[ -d mydir ]]`     |
| `-e`     | anything exists (file/dir/etc.) | `[[ -e path ]]`      |
| `-r`     | file is readable                | `[[ -r file.txt ]]`  |
| `-w`     | file is writable                | `[[ -w file.txt ]]`  |
| `-x`     | file is executable              | `[[ -x script.sh ]]` |
| `-s`     | file exists and isn't empty     | `[[ -s file.txt ]]`  |
| `-L`     | symbolic link exists            | `[[ -L link ]]`      |
| `-b`     | block device                    | `[[ -b /dev/sda ]]`  |
| `-c`     | character device                | `[[ -c /dev/tty ]]`  |
| `-p`     | named pipe exists               | `[[ -p mypipe ]]`    |

FILE:
-f  file
-d  directory
-e  exists
-r  readable
-w  writable
-x  executable
-s  non-empty

STRING:
-n  not empty
-z  empty

NUMBER:
-eq  equal
-ne  not equal
-gt  greater than
-lt  less than
-ge  greater/equal
-le  less/equal

```bash
`awk` is one of the most useful **Linux text-processing commands**. It is especially good for working with **columns and rows of text**.


Alice 20 CSE
Bob 21 ECE
Charlie 20 CSE

awk '{print $1}' students.txt

Alice
Bob
Charlie

```

### python with -as

```bash
with open("data.txt") as file:
    data = file.read()
```
