```
grep [options] "pattern" file
```

#### Simple search
```bash
grep "error" file.txt
```

#### Case insensitive
```bash
grep -i "error" file.txt
```

#### Show line numbers
```bash
grep -n "error" file.txt
```

#### Count matches
```bash
grep -c "error" file.txt
```

#### Invert match (not containing)
```bash
grep -v "error" file.txt

//or 
grep -v -n "error" file.txt
```

#### Extended regex
```bash
grep -E "cat|dog" file.txt
// prints all those that matches cat or dog
```

#### Recursive search
Recursive = go inside folders → then inside subfolders → then inside deeper folders… automatically
```bash
grep -r "error" 
```
It searches **EVERY file**:
- `.txt`
- `.java`
- `.log`
- `.png`
that is noisy and in-efficient 
so we use `include` and `exclude`
```bash
grep -r --include="*.java" "class" .
```

```bash
grep -r --exclude="*.log" "error" .
```
=> * = anything
```bash
grep -r --include="*.java" --exclude="Test*" "class" .
```

```bash
--include-dir or
grep -r "error" src/
--exclude-dir

grep -r --exclude-dir="node_modules" "error" .
```
#### Match whole word
```bash
grep -w "cat" file.txt
```

#### only show matched part
```bash
grep -o "error" file.txt
```

#### Show context
```bash
grep -A 2 "error" file.txt  # after
error happened
Line4
Line5
grep -B 2 "error" file.txt  # before
Line1
Line2
error happened
grep -C 2 "error" file.txt  # both
Line1
Line2
error happened
Line3
Line4
```

#### Multiple patterns
```bash
grep -e "error" -e "fail" file.txt
```

## ADV
```bash
ps aux | grep "chrome"
cat file.txt | grep "error"
dmesg | grep -i error
journalctl | grep ssh

```

a -> Show processes of **ALL users** (not just you)
u ->  Show in **user-friendly format** (more details like CPU, memory, owner)
x ->  Include processes **not attached to terminal**
