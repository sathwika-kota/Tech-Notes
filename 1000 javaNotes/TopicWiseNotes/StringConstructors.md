#### String Constructors in Java
|#|Constructor|Purpose (1-liner)|
|---|---|---|
|1|`String(byte[] b)`|Converts bytes → String using **default charset**|
|2|`String(byte[] b, Charset cs)`|Converts bytes → String using **given charset**|
|3|`String(byte[] b, int start, int len)`|Converts part of byte array → String|
|4|`String(byte[] b, int start, int len, Charset cs)`|Partial bytes → String with charset|
|5|`String(char[] c)`|Converts char array → String|
|6|`String(char[] c, int start, int count)`|Part of char array → String|
|7|`String(int[] codePoints, int offset, int count)`|Unicode code points → String|
|8|`String(StringBuffer sb)`|StringBuffer → String|
|9|`String(StringBuilder sb)`|StringBuilder → String|
## What is Charset? (1 line)

**Charset defines how characters are encoded into bytes and decoded back.**
Example: `UTF-8`, `UTF-16`, `ISO-8859-1`

```java
import java.nio.charset.StandardCharsets;

public class StringConstructorsDemo {
    public static void main(String[] args) {

        byte[] bytes = {65, 66, 67, 68};        // A B C D
        char[] chars = {'T', 'A', 'T'};
        int[] codes = {84, 65, 84};             // Unicode of T A T

        String s1 = new String(bytes);                          // byte[]
        String s2 = new String(bytes, 1, 2);                    // partial byte[]
        String s3 = new String(bytes, StandardCharsets.UTF_8);  // byte[] + charset

        String s4 = new String(chars);                           // char[]
        String s5 = new String(chars, 0, 2);                     // partial char[]

        String s6 = new String(codes, 0, 3);                     // unicode points

        StringBuffer sb = new StringBuffer("TAT");
        StringBuilder sb2 = new StringBuilder("TAT");

        String s7 = new String(sb);
        String s8 = new String(sb2);

        System.out.println(s1); // ABCD
        System.out.println(s2); // BC
        System.out.println(s3); // ABCD
        System.out.println(s4); // TAT
        System.out.println(s5); // TA
        System.out.println(s6); // TAT
        System.out.println(s7); // TAT
        System.out.println(s8); // TAT
    }
}
```

