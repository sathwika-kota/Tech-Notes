# ☕ Java Spring Boot REST Controller Template

Reusable template for creating REST APIs using Spring Boot.

---

## 📦 Basic REST Controller

```java
package com.example.demo.controller;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping
    public String getAllUsers() {
        return "List of users";
    }

    @GetMapping("/{id}")
    public String getUserById(@PathVariable Long id) {
        return "User ID: " + id;
    }

    @PostMapping
    public String createUser(@RequestBody String user) {
        return "User created: " + user;
    }

    @PutMapping("/{id}")
    public String updateUser(@PathVariable Long id,
                             @RequestBody String user) {
        return "Updated user " + id;
    }

    @DeleteMapping("/{id}")
    public String deleteUser(@PathVariable Long id) {
        return "Deleted user " + id;
    }
}
```

---

## 🧠 Why this works

• `@RestController` → marks class as REST API  
• `@RequestMapping` → sets base URL  
• `@GetMapping`, `@PostMapping` etc → map HTTP methods  
• `@PathVariable` → extracts URL values  
• `@RequestBody` → reads JSON body  

---

## 📌 When to use

✔ Building backend APIs  
✔ Connecting frontend to database  
✔ CRUD operations  

---

## 🔁 Production-style Version (With Service Layer)

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping
    public List<User> getAllUsers() {
        return userService.getAllUsers();
    }
}
```

---

## ⚠ Common mistakes

• Forgetting `@RequestBody`  
• Not handling exceptions  
• Returning raw Strings instead of proper objects  
• Mixing controller and business logic  

---

## 🔗 Related Concepts

• Spring Boot  
• Dependency Injection  
• Service Layer Pattern  
• Exception Handling  
• DTO Pattern  
