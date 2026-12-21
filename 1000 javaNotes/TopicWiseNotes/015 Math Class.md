#### Introduction to `Math` Class
- `Math` is a **final utility class** present in `java.lang`
- Automatically imported (no `import` needed)
- All methods are **static**
- Used for **basic + advanced mathematical operations**
You **do NOT create objects** of `Math

```java
// ❌ Not allowed
Math m = new Math();  // Compilation error
```

```java
public class MathClassDemo {

    public static void main(String[] args) {

        System.out.println("===== Java Math Class Demo =====\n");

        /* 1️⃣ Max & Min */
        int a = 10, b = 25;
        System.out.println("Max of a & b: " + Math.max(a, b));
        System.out.println("Min of a & b: " + Math.min(a, b));

        /* 2️⃣ Absolute Value */
        int neg = -50;
        System.out.println("\nAbsolute value of -50: " + Math.abs(neg));

        /* 3️⃣ Ceil, Floor, Round */
        double num = 5.6;
        System.out.println("\nCeil of 5.6: " + Math.ceil(num));
        System.out.println("Floor of 5.6: " + Math.floor(num));
        System.out.println("Round of 5.6: " + Math.round(num));

        /* 4️⃣ Square Root */
        double sq = 25;
        System.out.println("\nSquare root of 25: " + Math.sqrt(sq));

        /* 5️⃣ Power */
        System.out.println("\n2 power 3: " + Math.pow(2, 3));

        /* 6️⃣ Logarithms */
        System.out.println("\nNatural log of 10: " + Math.log(10));
        System.out.println("Log base 10 of 100: " + Math.log10(100));

        /* 7️⃣ Trigonometric Functions */
        double angle = Math.toRadians(30);
        System.out.println("\nSin(30°): " + Math.sin(angle));
        System.out.println("Cos(30°): " + Math.cos(angle));
        System.out.println("Tan(30°): " + Math.tan(angle));

        /* 8️⃣ Constants */
        System.out.println("\nValue of PI: " + Math.PI);
        System.out.println("Value of E: " + Math.E);

        /* 9️⃣ Random Numbers */
        double randomDouble = Math.random();
        int randomInt = (int) (Math.random() * 11); // 0 to 10

        System.out.println("\nRandom double (0.0 to 1.0): " + randomDouble);
        System.out.println("Random int (0 to 10): " + randomInt);

        /* 🔟 Degree ↔ Radian Conversion */
        System.out.println("\n180 degrees in radians: " + Math.toRadians(180));
        System.out.println("PI radians in degrees: " + Math.toDegrees(Math.PI));

        /* 1️⃣1️⃣ nextAfter */
        double start = 1.0;
        double direction = 2.0;
        System.out.println("\nNext floating value after 1.0 towards 2.0: "
                + Math.nextAfter(start, direction));

        System.out.println("\n===== End of Math Demo =====");
    }
}
```