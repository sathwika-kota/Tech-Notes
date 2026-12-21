#### Pointer 
A pointer is a separate variable that stores an address

```C++

int y = 10;
int* p = &y;
*p = 20;
cout << y;
```


```C++
# include <iostream>
using namespace std;

int main(){
     int x = 10 ;
     int* myptr;
     
     myptr = &x;
     cout << "value of x:";
     cout << x << endl;
     
     cout << "Address stored in myptr is : ";
     cout<< myptr << endl ;
     
     cout<< "Value of *myptr is :";
     cout<< *myptr << endl;
     
     return 0;
}

o/p :
value of x : 10
Address stored in myptr is : 0x7ffd2b32c7f4
value of *myptr is : 10
```
#### Reference
another name for the var itself . It is not a separate thing you follow; it simply is y under a diff name
```C++
int y = 10;
int& r = y;
r = 20;
cout << y;
```

```C++ 
# include <iostream>
using namespace std;

int main(){
     int y = 10;
     int& myref = y;
     
     y =30;
     cout<< "Value of y is" << y<< endl;
     cout<< "Value of myref after change in value of y is:" << myref << '\n';
     return 0;
}

o/p :
 value of y is 30
 value myref after change in value of y is : 30
```

