#### Java String Methods

| Method                                | Purpose                           | Key Points / Notes                                      | Example                                    |
| ------------------------------------- | --------------------------------- | ------------------------------------------------------- | ------------------------------------------ |
| `length()`                            | Returns number of characters      | Counts characters, not bytes                            | `"Ram".length()` → `3`                     |
| `charAt(int index)`                   | Returns character at index        | Index starts at `0`; throws `IndexOutOfBoundsException` | `"Java".charAt(1)` → `a`                   |
| `equals(Object obj)`                  | Compares content                  | Case-sensitive; **use this, not `==`**                  | `"java".equals("Java")` → `false`          |
| `equalsIgnoreCase(String s)`          | Compares ignoring case            | Very common in real apps                                | `"java".equalsIgnoreCase("JAVA")` → `true` |
| `compareTo(String s)`                 | Lexicographical comparison        | Case-sensitive; returns +ve, −ve, or 0                  | `"b".compareTo("a")` → `1`                 |
| `compareToIgnoreCase(String s)`       | Lexicographical, ignore case      | Same rules as `compareTo()`                             | `"a".compareToIgnoreCase("A")` → `0`       |
| `substring(int beginIndex)`           | Extracts from index to end        | End index = `length()`                                  | `"Hello".substring(2)` → `"llo"`           |
| `substring(int begin, int end)`       | Extracts partial string           | `end` is **exclusive**                                  | `"Hello".substring(1,4)` → `"ell"`         |
| `toUpperCase()`                       | Converts to uppercase             | Returns **new String**                                  | `"java".toUpperCase()` → `"JAVA"`          |
| `toLowerCase()`                       | Converts to lowercase             | Returns **new String**                                  | `"JAVA".toLowerCase()` → `"java"`          |
| `trim()`                              | Removes leading & trailing spaces | Does **not** remove middle spaces                       | `" hi ".trim()` → `"hi"`                   |
| **String Immutability**               | Strings can’t be changed          | Methods return **new object**                           | `"a".toUpperCase()` ≠ modify `"a"`         |
| `replace(char/CharSeq, char/CharSeq)` | Replaces characters               | Case-sensitive                                          | `"ball".replace('l','x')` → `"baxx"`       |
| `contains(CharSequence s)`            | Checks substring presence         | Returns boolean                                         | `"Java".contains("av")` → `true`           |
| `startsWith(String prefix)`           | Checks prefix                     | Case-sensitive                                          | `"Hello".startsWith("He")` → `true`        |
| `endsWith(String suffix)`             | Checks suffix                     | Case-sensitive                                          | `"Hello".endsWith("lo")` → `true`          |
| `isEmpty()`                           | Checks length == 0                | `" "` is **not** empty                                  | `"".isEmpty()` → `true`                    |
| `isBlank()`                           | Checks empty or whitespace        | Java 11+; better than `isEmpty()`                       | `" ".isBlank()` → `true`                   |
| `indexOf(char/String)`                | First occurrence index            | Returns `-1` if not found                               | `"Java".indexOf('a')` → `1`                |
| `lastIndexOf(char/String)`            | Last occurrence index             | Searches from end                                       | `"banana".lastIndexOf('a')` → `5`          |
| `String.valueOf(x)`                   | Converts to String                | Static method                                           | `String.valueOf(10)` → `"10"`              |
| `String.format()`                     | Formats string                    | Like `printf`                                           | `String.format("Age %d",20)`               |
| `subSequence(int start, int end)`     | Returns part of string            | Same as `substring()` in `String`                       | `"Hello".subSequence(1,4)` → `"ell"`       |

