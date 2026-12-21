#### Conditional 
 if-else , if-else -if , ternary
 switch case
#### Looping
for
do-while
while
#### Jump
goto 
return
break 
continue

``` C++
# include <iostream>
using namespace std;
int main(){
   int i =0 ;
loopstart:
  if(i<5){
    cout << i << " ";
    i++;
    goto loopstart;
 }
return 0;
}

o/p :
0 1 2 3 4 
```

