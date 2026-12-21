### less → view files smartly
#### Use:
```bash
less file.txt
```

👉 Scroll up/down
👉 Doesn’t load entire file (good for big logs)

#### Controls:
j / k → down/up
/word → search
q → quit

---
### head & tail

#### head → start of file

```bash
head file.txt
```
👉 first 10 lines
```bash
head -n 5 file.txt
```

#### tail → end of file

```bash
tail file.txt
```

#### Live logs (VERY IMPORTANT)

```bash
tail -f log.txt
```
👉 watches file in real-time

---
### sort

```bash
sort file.txt
```

👉 sorts lines alphabetically
#### Numeric sort

```bash
sort -n file.txt
```

#### Reverse

```bash
sort -r file.txt
```
---
### uniq (remove duplicates)

```bash
uniq file.txt
```

👉 removes consecutive duplicates ONLY
⚠️ So you usually do:

```bash
sort file.txt | uniq
```

#### Count duplicates

```bash
sort file.txt | uniq -c
```

---
###  wc (word count)

```bash
wc file.txt
```
👉 shows:
- lines
- words
- characters
#### Only lines

```bash
wc -l file.txt
```
#### Only words
```bash
wc -w file.txt
```

---
### find (search files)

```bash
find . -name "*.txt"
```
👉 finds all `.txt` files
#### Case insensitive

```bash
find . -iname "*.txt"
```

#### Find directories

```bash
find . -type d
```

---
### xargs (connect commands)

👉 Takes output and passes it as input to another command

```bash
echo "file.txt" | xargs cat
```


```bash
find . -name "*.txt" | xargs grep "error"
```

👉 search “error” in all txt files

---

```bash
cat log.txt | grep "error" | sort | uniq -c | sort -nr
```

---
```bash
journalctl -b | awk '$2 > 27 && $2 < 29 {print $1, $2, $6}' | wc -l
```
