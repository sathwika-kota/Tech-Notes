### basic start with new line
```C++
#include<iostream>
int main(){
std::cout<< "Hey Sathwika!!" << "\n";
std::coout<< "How do you do";
return 0;
}
```

###### alt use of "\n" ( new Line)
use "endl" instead of \n
```C++
#include<iostream>
int main(){
std::cout<< "Hey Sathwika!!" << std::endl << "How do you do"<< std::endl ;
std::cout<< "great!!"
return 0;
}
```

### Using namespace
```C++
#include<iostream>
using namespace std;

int main(){
cout<< "Hey Sathwika!!" << endl << "How do you do"<< endl ;
cout<< "great!!"
return 0;
}
```

```C++
#include<iostream>
using namespace std;

int main(){
int x, y;
cin >> x >> y;
cout << "Value of x:" << x <<"and Y: " <<y;
return 0;
}
```

#### Some Common HeaderFiles used in C++
```
#include<HeaderFile>
```

| Header File |               Purpose                |
| :---------- | :----------------------------------: |
| iostream    |     Input and output (cin, cout)     |
| string      |         Working with strings         |
| cmath       |  Mathematical functions (sqrt, pow)  |
| algorithm   |    Sorting, reversing, searching     |
| vector      |            Dynamic arrays            |
| map         |                 Maps                 |
| set         |                 Sets                 |
| queue       |      Queues and priority queues      |
| stack       |                Stack                 |
| iomanip     |   Output formatting (setprecision)   |
| numeric     | Mathematical operations (accumulate) |

### DataTypes

```C++
#include<bits/stdc++.h> // this header file includes almost all standard c++ library headers.
using namespace std;

int main(){
// int
int x = 10;
// long
long y = 16;
cout << y;
// long long
long long  z = 13
cout << z

// float , double
float x2 = 5.6;
float y2 = 5;
cout << "Value  of y : " << y; // out put is 5 cuz c++ donot display trailing zeros

double y3 = 5.67990
cout << "value of y2 :" <<y3;

// string and getline 
string s
cin >>s; // hey sathwika
cout << s; // hey ( only prints until next space)

string s1 ;
string s2;

cin >> s1 >> s2; // Hey -> s1 sathwika -> s2
cout << s1 << " " << s2; // hey sathwika

string str;
getline(cin , str); // hey striver
cout << str; // hey striver

// char
char ch = 'g';
cin >> ch;
cout << ch;

return 0;
}
```

##### sample program -1
```C++
#include<bits/stdc++.h> 

int main (){

int age;
cin >> age;

if( age >= 18){
cout << "Your an adult!";
}else{
cout << "You are not an adult!";
}

return 0;
}
```

##### sample program -2
```C++
#include<bits/stdc++.h> 

int main (){

int marks;
cin >> marks;

if( marks < 25){
cout << "F";
}
if ( marks >=25 && marks <= 44){
cout << "E"
}
if ( marks >=45 && marks <= 49){
cout << "D"
}
if ( marks >=50 && marks <= 59){
cout << "C"
}
if ( marks >=60 && marks <= 79){
cout << "B"
}
if ( marks >=80 && marks <= 100){
cout << "A"
}

return 0;
}
```
 making it better by trimming it down
```C++
#include<bits/stdc++.h> 

int main (){

int marks;
cin >> marks;

if( marks < 25){
cout << "F";
}
else if ( marks <= 44){
cout << "E"
}
else if ( marks <= 49){
cout << "D"
}
else if ( marks  <= 59){
cout << "C"
}
else if ( marks<= 79){
cout << "B"
}
else if ( marks<= 100){
cout << "A"
}

return 0;
}
```

##### sample program -3
```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int day;
    cin >> day;

    switch (day) {
        case 1: cout << "Monday"; break;
        case 2: cout << "Tuesday"; break;
        case 3: cout << "Wednesday"; break;
        case 4: cout << "Thursday"; break;
        case 5: cout << "Friday"; break;
        case 6: cout << "Saturday"; break;
        case 7: cout << "Sunday"; break;
        default: cout << "Invalid";
    }

    return 0;
}
```

### Array
```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int arr[5];

    // Taking 5 inputs
    for (int i = 0; i < 5; i++) {
        cin >> arr[i];
    }

    // Accessing the 4th element
    cout << arr[3] << endl;

    // Modifying the 4th element
    arr[3] = 16;

    cout << arr[3];

    return 0;
}
// input : 3 ,4 ,5, 7 , 10
//output : 7 , 16

```

```C++
#include <bits/stdc++.h>
using namespace std;

int main() {
    int arr[5];

    cin >> arr[0] >> arr[1] >> arr[2] >> arr[3] >> arr[4];

    cout << arr[3] << endl;

    arr[3] = 16;

    cout << arr[3];

    return 0;
}
// input : 3 , 4,5, 7, 0
// output : 7 , 16
```

##### 2D array
```C++
#include <bits/stdc++.h>
using namespace std;

int main (){

int arr[3][5];
arr[1][3] =68;
cout << arr[1][3];
return 0;
}
/* initializing of 2d array
int arr[3][5] = {
    {1, 2, 3, 4, 5},
    {6, 7, 8, 9, 10},
    {11, 12, 13, 14, 15}
};
*/
```

```C++
#include <bits/stdc++.h>
using namespace std;

int main (){

String S = "Sathwika";
cout << s[2]; //t

int len = s.size();
cout << s[len -2]; //i

s[len -3] ='P';
cout << s[len-3]; //P

return 0 ;
}
```

### While
```C++
#include <bits/stdc++.h>
using namespace std;

int main() {

    int i = 1;

    while (i <= 5) {
        cout << "Striver " << i << endl;
        i = i + 1;
    }

    return 0;
}
```

### Do While
```C++
#include <bits/stdc++.h>
using namespace std;

int main() {

int i = 2;

do {
    cout << "Striver " << i << endl;
    i = i + 1;
} while (i <= 1);

}
```

### Functions
#### No Parameters + No return Value
```C++
void printName() {
    cout << "Hey Striver!";
}

int main() {
    printName();
    return 0;
}
```

#### Parameters + No return value
```C++
void printName(string name) {
    cout << "Hey " << name;
}

int main() {
    string name;
    cin >> name;

    printName(name);
    return 0;
}
```

#### No Parameters + Return value
```C++
void printName(string name) {
    cout << "Hey " << name;
}

int main() {
    string name;
    cin >> name;

    printName(name);
    return 0;
}
```

####  Parameters + Return value
```C++
int sum(int num1, int num2) {
    int num3 = num1 + num2;
    return num3;
}

int main() {
    int num1, num2;
    cin >> num1 >> num2;

    int result = sum(num1, num2);
    cout << result;

    return 0;
}
```

### Pass By Value
```C++
#include <bits/stdc++.h>
using namespace std;

void doSomething(string &s) {
    s[0] = 't';

    cout << s << endl;
}

int main() {
    string s = "raj";

    doSomething(s);

    cout << s << endl;

    return 0;
}
```

### Pass By Reference
```C++
#include <bits/stdc++.h>
using namespace std;

void doSomething(int arr[], int n) {
    arr[0] += 100;

    cout << "Value inside function: " << arr[0] << endl;
}

int main() {
    int n = 5;
    int arr[n];

    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }

    doSomething(arr, n);

    cout << "Value inside main: " << arr[0] << endl;

    return 0;
}
```

### Pass By Reference Vs pass By Value
| Pass by Value           |     Pass By Reference     |
| :---------------------- | :-----------------------: |
| Copy of variable        |      Ref to Original      |
| separate parameter copy | Refers to original object |
