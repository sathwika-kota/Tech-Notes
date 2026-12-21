```C++                         
class Student {               // no public / private before class
private:                      // applies to everything below this until next label
     std::string name;
     int age;
public :                      // applies to everything below this
      void introduce();
      int getAge() const;     
};                            // note the semicolon;
```

