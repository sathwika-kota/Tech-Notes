### Why do we need to Use Spring Boot ?
```java
class OrderService{
private PaymentService paymentService = new PaymentService(); // TightCoupling
}
```
the above code has 3 major problems . So to solve these prb we got introduced to springBoot
 1. Tight Coupling 
 `Orderservice` is tightly dependent on `PaymentService` . In future if i need to use another `paymentService` than i need to change code and recompile it.
  2. Hard to test
  so here if u wanna test `OrderService` u def need `paymentService` else u can t move forward.
3. Scattered Object Creation 
so suppose u've a huge code so 10000 lines , there almost 1500 classes might be there and they have their respective objects created with new , & they are spread all around the heap , so managing these many will be hard (randomness) , 
so here we got introduced to DI (Dependency Injection) & IOC .
![[springFramework.png]]

spring framework provides the above modules to make Enterprise level applications  and wanted to deploy where ever you want .

### Spring Boot Internal Working
```java
//DemoApplication
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.CommandLineRunner;
import com.example.demo.RazorPaymentService;


@SpringBootApplication
public class DemoApplication implements CommandLineRunner{

	public static void main(String[] args) {

		SpringApplication.run(DemoApplication.class, args);
	}
    private RazorPaymentService paymentService = new RazorPaymentService();
    
	@Override
	public void run(String... args) throws Exception{
        String payment = paymentService.pay();
		System.out.println(payment);
	}
}

```

```java
package com.example.demo;

public class RazorPaymentService{
    public String pay(){
        String payment = "RazorPay  Payment";
        System.out.println(payment);
        return payment;
    }
}
```

```
output

RayzorPay Payment
RayzorPay Payment
```

### MTD 2
Dependency Injection using constructor (constructor DI)
this is more prefereable
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.CommandLineRunner;
import com.example.demo.RazorPaymentService;


@SpringBootApplication
public class DemoApplication implements CommandLineRunner{

	public static void main(String[] args) {

		SpringApplication.run(DemoApplication.class, args);
	}
    private RazorPaymentService paymentService ;

	public DemoApplication(RazorPaymentService paymentService){
		this.paymentService = paymentService;
	}
	@Override
	public void run(String... args) throws Exception{
        String payment = paymentService.pay();
		System.out.println(payment);
	}

}

```

```java

package com.example.demo;
import org.springframework.stereotype.Component;

@Component
public class RazorPaymentService{
    public String pay(){
        String payment = "RazorPay  Payment";
        System.out.println(payment);
        return payment;
    }
}
```
output same

Field DI 
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.CommandLineRunner;

@SpringBootApplication

public class DemoApplication implements CommandLineRunner{

public static void main(String[] args) {
SpringApplication.run(DemoApplication.class, args);
}

@Autowired
private RazorPaymentService paymentService ;


@Override

public void run(String... args) throws Exception{
String payment = paymentService.pay();
System.out.println(payment);

}
}
```
```java
package com.example.demo;
import org.springframework.stereotype.Component;

@Component

public class RazorPaymentService{

public String pay(){
String payment = "RazorPay Payment";
System.out.println(payment);
return payment;
}

}
```

---
### MTD 3
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.CommandLineRunner;


@SpringBootApplication
public class DemoApplication implements CommandLineRunner{

	public static void main(String[] args) {

		SpringApplication.run(DemoApplication.class, args);
	}
	
    private final RazorPaymentService paymentService ;

	public DemoApplication(RazorPaymentService paymentService){
		this.paymentService = paymentService;
	}
	@Override
	public void run(String... args) throws Exception{
        String payment = paymentService.pay();
	
		System.out.println(payment);
	}
		
}

```

```java
//paymentService.java
package com.example.demo;

public interface PaymentService {
    String pay();
}

```

```java
//RazorpaymentService
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
public class RazorPaymentService implements PaymentService{
    public String pay(){
        String payment = "RazorPay  Payment";
        System.out.println(payment);
        return payment;
    }
}
```

```java
// StripepaymentService
package com.example.demo;

//@Component
public class StripepaymentService implements PaymentService{
    @Override
    public String pay(){
        String payment = "String Payment";
        System.out.println(payment);
        return payment;
    }
}

```

```
output

RayzorPay Payment
RayzorPay Payment

```
----
Another pattern :

```java
application.properties

spring.application.name=demo
payment.provider = strip
debug = true // for logs
```


### mtd 4
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.CommandLineRunner;


@SpringBootApplication
public class DemoApplication implements CommandLineRunner{

	public static void main(String[] args) {

		SpringApplication.run(DemoApplication.class, args);
	}
	
    private final RazorPaymentService paymentService ;

	public DemoApplication(RazorPaymentService paymentService){
		this.paymentService = paymentService;
	}
	@Override
	public void run(String... args) throws Exception{
        String payment = paymentService.pay();
	
		System.out.println(payment);
	}
		
}

```

```java
//paymentService.java
package com.example.demo;

public interface PaymentService {
    String pay();
}

```

```java
//RazorpaymentService
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
@ConditionalOnProperty(name = "payment.provider" , havingValue = "RazorPay")
public class RazorPaymentService implements PaymentService{
    public String pay(){
        String payment = "RazorPay  Payment";
        System.out.println(payment);
        return payment;
    }
}
```

```java
// StripepaymentService
package com.example.demo;

import org.springframework.stereotype.Component;
@Component
@ConditionalOnProperty(name = "payment.provider" , havingValue = "stripePay")
public class StripepaymentService implements PaymentService{
    @Override
    public String pay(){
        String payment = "Stripe Payment";
        System.out.println(payment);
        return payment;
    }
}

```

```java
//application.properties

spring.application.name=demo
payment.provider = stripePay
debug = true // for logs
```

![[springbootrunning.png]]
![[springbootrunning2.png]]