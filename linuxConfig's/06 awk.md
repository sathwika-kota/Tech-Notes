awk 'condition { action }'
```bash
journalctl -b | awk '$2 > 27 && $2 < 29 {print $1, $2, $6}' | wc -l
```


| 🔹 Purpose        | 🧩 Syntax                     | 📌 Example                             | 💡 Meaning          |
| ----------------- | ----------------------------- | -------------------------------------- | ------------------- |
| Basic usage       | `awk 'pattern {action}' file` | `awk '{print}' file`                   | Process each line   |
| Print entire line | `{print}`                     | `awk '{print}' file`                   | Print all lines     |
| Print column      | `{print $1}`                  | `awk '{print $1}' file`                | Print first column  |
| Multiple columns  | `{print $1, $2}`              | `awk '{print $1,$2}' file`             | Print columns 1 & 2 |
| Filter by pattern | `/pattern/ {action}`          | `awk '/error/ {print}' file`           | Lines with "error"  |
| Condition         | `$1 == "abc"`                 | `awk '$1=="cat"' file`                 | Match column value  |
| Numeric condition | `$3 > 100`                    | `awk '$3 > 100 {print}' file`          | Filter numbers      |
| Field separator   | `-F "sep"`                    | `awk -F "," '{print $1}' file.csv`     | Set delimiter       |
| BEGIN block       | `BEGIN {}`                    | `awk 'BEGIN {print "start"}' file`     | Run before file     |
| END block         | `END {}`                      | `awk 'END {print "done"}' file`        | Run after file      |
| Variables         | `{x = $1}`                    | `awk '{x=$1; print x}' file`           | Store values        |
| Sum values        | `{sum += $1}`                 | `awk '{sum+=$1} END {print sum}' file` | Add column          |
| Line number       | `NR`                          | `awk '{print NR, $0}' file`            | Show line number    |
| Number of fields  | `NF`                          | `awk '{print NF}' file`                | Count columns       |
log files :
journalctl ✅ (primary)
/var/log/pacman.log ✅// not present default
only 2

systemctl status sshd
journalctl -u sshd
