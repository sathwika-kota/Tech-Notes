#### What is an Enum? 
An **enum (enumeration)** is a **special Java type** used to represent a **fixed set of constants**.
### ❓ What
Examples:
- Days → MON, TUE, WED…
- Months → JAN, FEB, MAR…
- Status → SUCCESS, FAILED, PENDING
```java
enum Day {
    MON, TUE, WED, THU, FRI, SAT, SUN
}
```
### ❓ Why

Because these values:
- **Should not change**
- **Should not allow invalid values**
- **Should be type-safe**

#### Problem With `public static final` Constants
###### ❌ Old Way (BAD PRACTICE)
```java
public class Status {
    public static final String SUCCESS = "SUCCESS";
    public static final String FAILED = "FAILED";
}
```
Usage:
```java
if (status.equals("SUCESS")) {   // typo 😵
}
```
### ⚠ Problems
- ❌ **No compile-time safety**
- ❌ **Spelling mistakes**
- ❌ **Duplicate strings**
- ❌ **Hard to refactor**

#### Enums Solve This Problem
##### Enum Version
```java
enum Status {
    SUCCESS,
    FAILED
}
```
Usage:
```java
Status s = Status.SUCCESS;

if (s == Status.SUCCESS) {
    System.out.println("Success");
}
```


### ✅ Benefits
- ✔ Compile-time safety
- ✔ No invalid values
- ✔ Cleaner code
- ✔ IDE support (autocomplete)

#### How Enums Are Created
```java
enum Color {
    RED, GREEN, BLUE
}
```
 Behind the scenes → **this is NOT just constants**  
An enum is **a full-fledged class**.

#### Internal Working of Enums (VERY IMPORTANT)
##### What Compiler Actually Creates
```java
final class Color extends Enum<Color> {
    public static final Color RED = new Color("RED", 0);
    public static final Color GREEN = new Color("GREEN", 1);
    public static final Color BLUE = new Color("BLUE", 2);
}
```
### Key Points

- Enum **extends `java.lang.Enum`**
- Enum is **final** → cannot be extended
- Each constant is:
    - `public static final`
    - An **object**, not a primitive
That’s why:
```java
Color.RED instanceof Color  // true
```

#### Built-in Enum Methods (ALL OF THEM)

`ordinal()`
Returns **position (index)** of enum constant.
```java
enum Day { MON, TUE, WED }

System.out.println(Day.MON.ordinal()); // 0
System.out.println(Day.TUE.ordinal()); // 1
```
⚠ **Interview Warning**

 ❌ Never store ordinal in DB  
 ❌ Changing order breaks logic
### `name()`
Returns **exact enum constant name**
```java
System.out.println(Day.MON.name()); // "MON"
```

### `toString()`
By default → same as `name()`
```java
System.out.println(Day.MON);        // MON
System.out.println(Day.MON.toString()); // MON
```
You **can override** it (later section)

### `valueOf(String)`
Converts **String → Enum**

```java
Day d = Day.valueOf("MON");
System.out.println(d); // MON
```
⚠ If invalid:
```java
Day.valueOf("mon"); // ❌ IllegalArgumentException
```

### `values()`
Returns **array of all constants**
```java
for (Day d : Day.values()) {
    System.out.println(d);
}
```
Output:
```java
MON
TUE
WED
```

### Adding Fields & Methods to Enums

 THIS IS WHERE ENUMS BECOME POWERFUL
##### Example: Enum with Fields
```java
enum Level {
    LOW(1),
    MEDIUM(2),
    HIGH(3);

    private int priority;

    Level(int priority) {   // constructor is private by default
        this.priority = priority;
    }

    public int getPriority() {
        return priority;
    }
}
```
Usage:
```java
System.out.println(Level.HIGH.getPriority()); // 3
```

### ⚠ Important Rules

- Enum constructors are **private**
- Objects are created **automatically**
- You cannot do:
```java
new Level(); // ❌
```

```java
PLACED(1, "Order has been placed"),
SHIPPED(2, "Order has been shipped"),
DELIVERED(3, "Order delivered successfully"),
CANCELLED(4, "Order was cancelled");
```

#### What Is This REALLY?
 These are **NOT function calls**  
 These are **NOT variables**
##### ✅ They are ***enum constant object creations***
Each line creates **ONE OBJECT** of the enum.
Think of it as:

```java
new OrderStatus(1, "Order has been placed");
new OrderStatus(2, "Order has been shipped");
```


```java
enum OrderStatus {

    PLACED(1, "Order has been placed"),
    SHIPPED(2, "Order has been shipped"),
    DELIVERED(3, "Order delivered successfully"),
    CANCELLED(4, "Order was cancelled");

    // fields
    private int code;
    private String message;

    // constructor (implicitly private)
    OrderStatus(int code, String message) {
        this.code = code;
        this.message = message;
    }

    // getter methods
    public int getCode() {
        return code;
    }

    public String getMessage() {
        return message;
    }

    // custom method
    public boolean isFinalState() {
        return this == DELIVERED || this == CANCELLED;
    }

    // overriding toString()
    @Override
    public String toString() {
        return name() + " [code=" + code + ", message=" + message + "]";
    }
}

public class EnumWithFieldsDemo {

    public static void main(String[] args) {

        // 1️⃣ Access enum constant
        OrderStatus status = OrderStatus.PLACED;

        System.out.println("Current Status: " + status);

        // 2️⃣ Access fields using methods
        System.out.println("Code: " + status.getCode());
        System.out.println("Message: " + status.getMessage());

        // 3️⃣ Enum in switch
        switch (status) {
            case PLACED -> System.out.println("Prepare the order");
            case SHIPPED -> System.out.println("Order is on the way");
            case DELIVERED -> System.out.println("Close the order");
            case CANCELLED -> System.out.println("Refund the amount");
        }

        // 4️⃣ values() – iterate all enum constants
        System.out.println("\nAll Order Status:");
        for (OrderStatus s : OrderStatus.values()) {
            System.out.println(s);
        }

        // 5️⃣ valueOf()
        OrderStatus fromString = OrderStatus.valueOf("SHIPPED");
        System.out.println("\nConverted from String: " + fromString);

        // 6️⃣ ordinal() and name()
        System.out.println("\nName: " + status.name());
        System.out.println("Ordinal: " + status.ordinal());

        // 7️⃣ Custom enum method
        System.out.println("\nIs final state? " + status.isFinalState());
        System.out.println("Is final state? " + OrderStatus.DELIVERED.isFinalState());
    }
}
```

- Enum constants are **objects**
- Enum can have:
    - fields
    - constructor
    - methods
- Constructor is **private**
- Enum works in:
    - switch
    - loops
- `values()`, `valueOf()`, `ordinal()`, `name()` usage
- `toString()` override
##### Overriding `toString()`
```java
enum Status {
    SUCCESS, FAILED;

    @Override
    public String toString() {
        return name().toLowerCase();
    }
}
```

```java
System.out.println(Status.SUCCESS); // success
```

##### Enums in `switch` Statements
#### Old Switch (Java ≤11)
```java
enum Day { MON, TUE, WED }

switch (day) {
    case MON:
        System.out.println("Monday");
        break;
    case TUE:
        System.out.println("Tuesday");
        break;
}
```

##### New Switch Expression (Java 12+)
```java
String result = switch (day) {
    case MON -> "Monday";
    case TUE -> "Tuesday";
    case WED -> "Wednesday";
};
```

✅ No `break`  
✅ Must cover all cases  
✅ Can return values

##### Nested Enums
Enums can be declared **inside a class**
```java
class Order {

    enum Status {
        PLACED,
        SHIPPED,
        DELIVERED
    }
}
```
Usage:
```java
Order.Status s = Order.Status.PLACED;
```

java :

```java
class Order {

    // Nested Enum (implicitly static)
    enum Status {
        PLACED,
        SHIPPED,
        DELIVERED
    }

    // Order fields
    private int orderId;
    private Status status;

    // Constructor
    public Order(int orderId, Status status) {
        this.orderId = orderId;
        this.status = status;
    }

    // Getter
    public Status getStatus() {
        return status;
    }

    // Setter
    public void setStatus(Status status) {
        this.status = status;
    }

    // Display order details
    public void showOrder() {
        System.out.println("Order ID: " + orderId);
        System.out.println("Status: " + status);
    }
}

public class NestedEnumDemo {

    public static void main(String[] args) {

        // 1️⃣ Access enum using outer class name
        Order.Status status = Order.Status.PLACED;

        // 2️⃣ Create Order object
        Order order = new Order(101, status);

        order.showOrder();

        // 3️⃣ Change enum value
        order.setStatus(Order.Status.SHIPPED);
        order.showOrder();

        // 4️⃣ Use enum in switch
        switch (order.getStatus()) {
            case PLACED -> System.out.println("Order is placed");
            case SHIPPED -> System.out.println("Order is on the way");
            case DELIVERED -> System.out.println("Order completed");
        }

        // 5️⃣ Iterate using values()
        System.out.println("\nAll Status values:");
        for (Order.Status s : Order.Status.values()) {
            System.out.println(s);
        }

        // 6️⃣ Convert String to enum using valueOf()
        Order.Status fromString = Order.Status.valueOf("DELIVERED");
        System.out.println("\nConverted from String: " + fromString);

        // 7️⃣ name() and ordinal()
        System.out.println("\nName: " + fromString.name());
        System.out.println("Ordinal: " + fromString.ordinal());
    }
}
```

Nested enums are:
- **implicitly static**
- Independent of outer class object