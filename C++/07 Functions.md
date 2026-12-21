C++ supports adv features function overloading , default arg  , inline func 

```C++
// Declaration
int add( int , int);

//Definition
 int add( int a , int b){
 return a+b;
 }
```

#### Types of Functions
- Based on Origin ( Lib functions , User defined)
- Based on input and return Type

:: ( Scope resolution operator in C++) is used to define a func outside of a class declaration.

### Pass By Reference
passing arg to a function . this allows the function directly modify the original value stored in memory.

```C++
# include <iostream>
using namespace std;

void UpdateVal(int &num){
   num = num + 24;
}
int main(){
   
   int num = 20;
   cout<< "Before :" << num << endl;
   UpdateVal(num);
   Cout<< "After :" << num << endl;
 return o;  
}
```

```C++
# include <iostream>
using namespace std;

void SwapVal(int &a , int &b){
   int temp = a;
   a =b ;
   b = temp;
}
int main(){
   
   int a = 20  , b = 10;
   cout<< "a:" << a << "b:" << b << endl;
   SwapVal(a,b);
   Cout<< "a:" <<a<< "b:" << b<< endl;
 retrun 0;  
}
```

### Pass By value
A copy of the actual value is passed to the function , original var not modified.

```C++
# include <iostream>
using namespace std;

void UpdateVal(int num){
   num = num + 24;
   cout<< "Modified :" <<num << endl;
}
int main(){
   
   int num = 20;
   cout<< "Before :" << num << endl;
   UpdateVal(num);
   Cout<< "After :" << num << endl;
}

o/p:
Before : 20
Modified : 44
After : 20
```

### Lambda Expression
introduced in C++11
- used to assign custom logic in sort , for_each , find_if.
-  used in callbacks , event handling for async tasks.

```C++
 # include <iostream>
 using namespace std;
 
 int main(){
    auto res = [](int x){
      return x+x;
    };
    cout << res(5);
    retrun 0;
 }
```

#### Lambda Expression
```C++
[](int a)-> int {return a-1;}; //(Body)
//start of lambda // Paramter List
```

##### Capture clause





















































`??// For Arrays look GFG //??` 

```C++
# include <iostream>
using namespace std;

int main (){
char arr[] = { 1,2,3,4};

cout<< "Size of Arr" << sizeof(arr)<< endl;
for( int i =0 ; i< 4 ; i++){
cout << arr[i] << "" ;
}
return 0;
}
```

