| Method          | Syntax                    | Usage                      | Example → Output                       |
| --------------- | ------------------------- | -------------------------- | -------------------------------------- |
| `charAt()`      | `str.charAt(index)`       | Gets character at position | `"BroCode".charAt(0)` → `B`            |
| `indexOf()`     | `str.indexOf(value)`      | First position of value    | `"BroCode".indexOf("o")` → `2`         |
| `lastIndexOf()` | `str.lastIndexOf(value)`  | Last position of value     | `"BroCode".lastIndexOf("o")` → `4`     |
| `length`        | `str.length`              | Total characters           | `"BroCode".length` → `7`               |
| `trim()`        | `str.trim()`              | Removes spaces start/end   | `"  BroCode  ".trim()` → `"BroCode"`   |
| `toUpperCase()` | `str.toUpperCase()`       | Converts to uppercase      | `"bro".toUpperCase()` → `BRO`          |
| `toLowerCase()` | `str.toLowerCase()`       | Converts to lowercase      | `"BRO".toLowerCase()` → `bro`          |
| `repeat()`      | `str.repeat(n)`           | Repeats string             | `"Bro".repeat(3)` → `BroBroBro`        |
| `startsWith()`  | `str.startsWith(value)`   | Checks beginning           | `"BroCode".startsWith("Bro")` → `true` |
| `includes()`    | `str.includes(value)`     | Checks if exists           | `"BroCode".includes("Code")` → `true`  |
| `replaceAll()`  | `str.replaceAll(old,new)` | Replace all matches        | `"1-2-3".replaceAll("-","")` → `123`   |
| `padStart()`    | `str.padStart(len,char)`  | Adds at start              | `"123".padStart(5,"0")` → `00123`      |
| `padEnd()`      | `str.padEnd(len,char)`    | Adds at end                | `"123".padEnd(5,"0")` → `12300`        |
