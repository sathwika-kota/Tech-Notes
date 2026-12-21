![[springbootRESTAPI.png]]

**Controller** : this validates the requests
**Model Data** : Data is usually stored 
**View** : sends data in particular form JSON or HTML

![[springbootRESTAPI2.png]]
**Dispatcher Servlet** : job is to take the request and search for the corresponding Handler & send the request.
![[springbootRESTAPI3.png]]
### 3-Layer Architecture
![[springbootRESTAPI4.png]]

### Presentation Layer (Controller Layer)
This is the **entry point** of your application.
It:
- Receives HTTP requests
- Sends responses
- Talks with frontend/client
- Uses DTOs
In Spring Boot this is usually:
```java
@RestController
// extend form of RestController
//@Controller
//@ResponseBody
```

```java
@RestController
@RequestMapping("/users")
public class UserController {

    @Autowired
    private UserService userService;

    @PostMapping
    public UserDTO createUser(@RequestBody UserDTO dto) {
        return userService.createUser(dto);
    }
}
```

### DTO (Data Transfer Object)
Presentation Layer ⇄ Service Layer uses DTOs.
DTOs are used to transfer only required data.

Example:
```java
public class UserDTO {
    private String name;
    private String email;
}
```
Why DTO?
Suppose database entity contains:
```java
password
bankDetails
internalId
```
You should NOT expose these to frontend.
DTO protects data.

### Service Layer
This is the **brain** of the application.
It:
- Contains business logic
- Performs validations
- Processes data
- Coordinates operations
In Spring Boot:
```java
@Service
```

```java
@Service
public class UserService {

    @Autowired
    private UserRepository repository;

    public UserDTO createUser(UserDTO dto) {

        // business logic
        if(dto.getEmail().contains("@gmail.com")) {

            User user = new User();
            user.setName(dto.getName());
            user.setEmail(dto.getEmail());

            repository.save(user);
        }

        return dto;
    }
}
```

### Persistence Layer (Repository Layer)
This layer talks directly with database.
It:
- Saves data
- Fetches data
- Deletes data
- Updates data
```java
@Repository
```
                   or
```java
JpaRepository
```

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {

}
```

### Entity
Between Service Layer and Persistence Layer you see:
**Entity ⇄ Entity**
Entity represents database table.
Example:
```java
@Entity
public class User {

    @Id
    @GeneratedValue
    private Long id;

    private String name;
    private String email;
}
```
