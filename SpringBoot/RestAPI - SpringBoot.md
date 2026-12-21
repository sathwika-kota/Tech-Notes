```java
package com.example.SpringBootPract.dto;

public class Studentdto {

private Long id;
private String name;
private String email;

public Studentdto(Long id, String name, String email) {
this.id = id;
this.name = name;
this.email = email;
}

public Studentdto(){
  
}

public Long getId() {
return id;
}

public void setId(Long id) {
this.id = id;
}

public String getName() {
return name;
}

public void setName(String name) {
this.name = name;
}

public String getEmail() {
return email;
}

public void setEmail(String email) {
this.email = email;
}
}
```

in springBoot if we use @Data will replace the entire BoilerPlate Code  like Getters&Setter , hashCode , equals , constructor etc 

![[sbrunning.png]]




