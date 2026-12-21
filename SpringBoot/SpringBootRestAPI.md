#### @SpringBootApplication
→ Main annotation to start a Spring Boot app.  
→   **Combines:**
   - @Configuration
   - @EnableAutoConfiguration
   - @ComponentScan
#### @RestController  
→ Used to create REST APIs.  
This class will talk to internet(browser , postman , frontend) this class sends data like JSON / text instead of web pages.
→ **Combines:**
   - @Controller
   - @ResponseBody  
→ Returns JSON/text directly (not HTML pages)

#### @GetMapping  
→ Handles HTTP GET requests  
→ Used to FETCH data from server  

#### @PostMapping  
→ Handles HTTP POST requests  
→ Used to SEND data to server (create new data)

#### @PutMapping  
→ Handles HTTP PUT requests  
→ Used to UPDATE existing data

#### @PathVariable  
→ Takes value from URL and puts into method parameter  

##### Example:
```java

 @GetMapping("/user/{id}")
public User getUser(@PathVariable int id)
```

#### @ResponseEntity  
→ Used to send:
   - response body
   - HTTP status code
   - headers  
##### Example:
```jaav

return new ResponseEntity<>(data, HttpStatus.OK)
```
#### @Service  
→ Marks a class as service layer (business logic)  
→ Spring automatically manages it as a bean

#### @RequestBody
-> Take the data "User sends" & put into my object.
