**LocalDate** : Represents a date without a time zone.
**LocalTime**: Represents a time without a date or time zone.
**LocalDateTime**: Represents a date and time without a time zone.
 **ZonedDateTime:** Represents a date and time with a time zone.
 **Instant** :Represents an instantaneous point on the timeline, typically used for machine timestamps.
**Duration**: Represents a duration of time between two points in time.
Period: Represents a period of time between two dates.
**DateTimeFormatter**: Formats and parses dates and times.

#### LocalDate :

Month is an enum
```java
import java.time.LocalDate;
import java.time.Month;

public class test{
     public static void main(String[] args){
     
        LocalDate now = LocalDate.now();
        LocalDate customDate = LocalDate.of(2006,4,23);
        LocalDate yesterday = now.minusDays(1);
        LocalDate pastDate = now.minusMonths(100);
        int dayOfMonth = now.getDayOfMonth();
        Month month = now.getMonth();
        int year = now.getYear();
        
        System.out.println(yesterday);
        System.out.println(pastDate);
        System.out.println(dayOfMonth);
        System.out.println(month);
        System.out.println(year);
        
        if(now.isAfter(customDate)){
                System.out.println("Han Bhai");
        }
     }
}
```


#### LocalTime :

```java
import java.time.LocalDate;

public class Test{
      public static void main(String[] args){
      
      LocalTime now = LocalTime.now();
      LocalTime customtime = LocalTime.of(14,30);
      LocalTime parsedTime = LocalTime.parse("15:30:45");
      LocalTime BeforeOneHour = now.minusHours(1);
      
      System.out.printl(parsedTime);
      System.out.println(BeforeOneHour);
      
      if(now.isAfter(BeforeOneHour)){
           System.out.println("Han bhai");
      }
      
      }
}
```

#### LocalDateTime :

```java
import java.time.LocalDateTime;

public class test{
      public static void main(String[] args){
           LocalDateTime now = LocalDateTime.now();
           LocalDateTime myDate = LocalDateTime.parse("2023-01-23T00:00:00");
           LocalDateTime myDate2 = LocalDateTime.parse("2023-01-23T13:48");
           System.out.println(myDate);
           System.out.println(myDate2);
      }
}
```

Gives out error : cuz of date formatting
```java
import java.time.LocalDateTime;

public class test{
      public static void main(String[] args){
           LocalDateTime now = LocalDateTime.now();
           LocalDateTime myDate2 = LocalDateTime.parse("2023/01/23T13:48");
           System.out.println(myDate2);
      }
}
```

#### ZonedDateTime:

```java
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.util.Set;

public class Test {
    public static void main(String[] args) {

        ZonedDateTime now = ZonedDateTime.now();

        Set<String> availableZoneIds = ZoneId.getAvailableZoneIds();
        System.out.println(availableZoneIds.size());
        availableZoneIds.forEach(System.out::println);

        ZonedDateTime newYorkFixedTime =
                ZonedDateTime.of(2000, 12, 1, 14, 30, 30, 0,
                        ZoneId.of("America/New_York"));
        System.out.println(newYorkFixedTime);

        ZonedDateTime indiaTime =
                ZonedDateTime.now(ZoneId.of("Asia/Kolkata"));
        System.out.println(indiaTime);

        ZonedDateTime newYorkNow =
                ZonedDateTime.now(ZoneId.of("America/New_York"));
        System.out.println(newYorkNow);

        ZonedDateTime zdt =
                ZonedDateTime.parse("2023-04-23T10:30:00-04:00[America/New_York]");
        System.out.println(zdt);
    }
}
```

```java
public class Test{
      public static void main(String[] args){
          long currentTimeMillis = System.currentTimeMillis();
          System.out.println(currentTimeMillis);
          
      }
}
```





#####  Instant
```java

import java.time.Instant;
import java.time.ZoneId;
import java.time.ZonedDateTime;

public class Test {
    public static void main(String[] args) {

        long currentTimeMillis = System.currentTimeMillis();
        System.out.println(currentTimeMillis);

        Instant now = Instant.now();
        System.out.println(now);

        ZonedDateTime zonedTime =
                now.atZone(ZoneId.systemDefault());

        System.out.println(zonedTime);
    }
}

```

`ChronoUnit` is an **enum** in Java (`java.time.temporal`) that represents **units of time**.

```java
import java.time.Duration;
import java.time.Instant;
import java.time.temporal.ChronoUnit;

public class Test{
      public static void main(String[] args){
          Instant start = Instant.now();
          Instant end = Instant.now();
          Duration d1 = Duration.between(start , end);
          Duration d2 = Duration.of(1, ChronoUnit.MILLIS);
          System.out.println(d1);
          System.out.println(d2);
      }
}
```

```java
import java.time.Duration;
import java.time.Instant;
import java.time.temporal.ChronoUnit;

public class Test{
      public static void main(String[] args){
          Instant start = Instant.now();
          int sum =0 ;
          for( int i =0 ; i< 1000; i++){
               sum += i+1;
          }
          Instant end = Instant.now();
          Duration d1 = Duration.between(start, end);
          Duration d2 = Duration.of(1, ChronoUnit.MILLIS);
          System.out.println(d1);
          System.out.println(d2);
      }
}
```

```java
import java.time.LocalDate;
import java.time.LocalDate;
import java.time.Duration;

public class Test{
      public static void main(String[] args){
          LocalDate a = LocalDate.now();
          LocalDate b = LocalDate.now();
          Duration duration1 = Duration.between(a,b);
          System.out.println(duration1);
      }
}
```

u get the error because ;
```

You tried to calculate a time-based difference (seconds) on a date-only object.

In short 👇

❌ LocalDate does NOT support seconds
❌ Duration works in seconds & nanos
```

```java
import java.time.LocalDate;
import java.time.LocalDate;
import java.time.Duration;

public class Test{
      public static void main(String[] args) throws InterruptedException{
          LocalDate a = LocalDate.now();
          Thread.sleep(2000);
          LocalDate b = LocalDate.now();
          Duration duration1 = Duration.between(a,b);
          System.out.println(duration1);
      }
}
```
still u get the same error 

```java
import java.time.LocalDate;
import java.time.Period;

public class Test{
      public static void main(String[] args) throws InterruptedException{
          LocalDate now= LocalDate.now();
          LocalDate then = LocalDate.of(2006,4,23);
          Period period = Period.between(now , then);
          System.out.println(period);
      }
}
```

#### DateTimeFormatter

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

public class Test{
      public static void main(String[] args){
      
           LocalDate localDate = LocalDate.now();
           
           DateTimeFormatter myFormatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
           
           String format = localDate.format(myFormatter);
           
           System.out.println(localDate);
      }
}
```

if u change the format of date format u get error like below code :
```java
import java.time.LocalDate;

public class Test{
      public static void main(String[] args){
            
           String date = "23/04/2006";
           LocalDate localDate = LocalDate.parse(date);
           
           System.out.println(localDate);
      }
}
```
here we got error because of the format , ny default, `LocalDate.parse()` expects **ISO format**: yyyy-MM-dd

##### Combinational with DateFormatter

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

public class Test{
      public  static void main(String[] args){
      
      String date = "23/04/2006";
      DateTimeFormatter dateTimeFormatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
      LocalDate parse = LocalDate.parse(date , dateTimeFormatter);
      System.out.println(parse);
      }
}
```

```java
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;

public class Test {
    public static void main(String[] args) {

        String dateTimeString = "2023-04-24 10:30:45 IST";

        DateTimeFormatter formatter =
                DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss z");

        ZonedDateTime zonedDateTime =
                ZonedDateTime.parse(dateTimeString, formatter);

        System.out.println(zonedDateTime);
    }
}

```

```
// y - year
// M - month of year
// d - day of month
// H - hour of day (0-23)
// h - hour of am/pm (1-12)
// m - minute of hour
// s - second of minute
// S - fraction of second
// a - am/pm marker
// E - day of week
// D - day of year
// F - day of week in month
// w - week of year
// W - week of month
```

| Input has | Use |
| --------- | --- |
| IST, UTC  | z   |
| +05:30    | XXX |

```java
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;

public class Test {
    public static void main(String[] args) {

        String dateTimeString = "2023-04-24 10:30:45+05:30";

        DateTimeFormatter formatter =
                DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ssXXX");

        ZonedDateTime zonedDateTime =
                ZonedDateTime.parse(dateTimeString, formatter);

        System.out.println(zonedDateTime);
    }
}

```
