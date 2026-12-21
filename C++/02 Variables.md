In C++, variables are containers - store data in memory. 
define how data is stored, accessed, and manipulated. 

A variable has `three` components:
- ***Data Type:*** Defines the kind of data stored (e.g., int, string, float).
- ***Variable Name:*** A unique identifier following C++ naming rules.
- ***Value:*** The actual data assigned to the variable.

```C++
#include <iostream>
using namespace std;

int main() {
    
    // Creating an integer variable
    int num = 3;
    // Accessing and printing above variable
    cout << num << endl;
    // Update the value
    num = 7;
    // Printing the updated value
    cout << num;
    
    return 0;
}
o/p :
3
7
```

## Rules For Naming Variable
The names given to a variable are called ***identifiers***. There are some rules for creating these identifiers (names):

- A name can only contain ***letters*** (A-Z or a-z), ***digits*** (0-9), and ***underscores (_)***.
- It should start with a **letter or an underscore only.***
- It is case sensitive.
- The name of the variable should not contain any white-space and special characters (i.e. #, $, %, *, etc).
- We cannot use C++ keyword (e.g. float, double, class) as a variable name.

## Memory Management of Variables

- Local (automatic) variables may contain garbage (indeterminate) values if not initialized.
- `Global` and `static` variables - `automatically initialized to zero`.
- Initialization assigns a meaningful value using the assignment operator.
- Variables represent specific memory locations, accessed via their names.
- `Different variables` may be stored in `different memory` segments based on their storage class.
