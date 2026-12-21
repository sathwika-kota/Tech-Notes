allocates and release memory at runtime .
- Flexibility
- prevent memory wastage
#### New
allocates memory from free store ( heap) & return addr.

```C++
# include <iostream>
# include <memory>
using namespace std;

int main(){

int *nptr;//Declared
// Allocate & intialize
nptr = new int(6);
cout << *nptr <<endl;
cout<< nptr
return 0;
 
}

O/P:
6
0xb52dc20
```
#### Delete
releases the allocated memory when no longer used.

