```
^      # start of line
$      # end of line
.      # any character
*      # 0 or more
+      # 1 or more
[abc]  # a OR b OR c
[^abc] # NOT a, b, c
[0-9]  # digits

```

```
LINUX TEXT PROCESSING TOOLS
- grep → searches for patterns (text) in files using regex
- sed → edits and transforms text streams (find, replace, delete)
- awk → processes and analyzes structured text (columns, conditions, calculations)
```
### Searching for texts
```bash
grep "error" file.txt
```

with regex : 
```bash
grep "^error" file.txt     # lines starting with "error"
grep "error$" file.txt     # lines ending with "error"
grep "e.*r" file.txt       # e...r pattern
```
--------
```
sed 's/cat/dog/g' file.txt
```
s / pattern / replacement / flags
s -> substitute
#### with regex :
```
sed 's/[0-9]/#/g' file.txt   # replace all digits with #
```
----
awk '/error/' file.txt
pattern { action }
#### with regex :
```bash
awk '/^[0-9]+/' file.txt       # lines starting with numbers
```
---
```bash
find . -regex ".*\.txt"
```
---
```bash
if [[ $name =~ ^[A-Z][a-z]+$ ]]; then
  echo "Valid name"
fi
```
---
```bash
if [[ $name =~ ^[A-Z][a-z]+$ ]]; then
  echo "Valid name"
fi
```
---
```bash
ps aux | grep "chrome"
```
---


