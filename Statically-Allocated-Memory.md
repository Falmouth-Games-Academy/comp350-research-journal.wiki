Statically Allocated Memory is when a variable is declared at the beginning of a program, `global` and `static` commands can create variables that fall into this category. Pretty much the opposite to dynamically allocated memory, more info on this can be found [here](https://github.com/Falmouth-Games-Academy/comp350-research-journal/wiki/Dynamically-Allocated-Memory).

Here is an example of how you would declare a statically allocated variable:
```c++
#include "aclass.h"

int x = 5; // declaration and definition of a global variable.

void func()
{
    static int y = 5; // declaration and definition of a static variable.
}
```
Statically allocated memory produces more efficient code than dynamic memory due to its fixed size, the compiler will also throw an exception to any `null` value before the program starts.

![](https://www.researchgate.net/profile/Prabhudev_Irabashetti/publication/265166374/figure/fig2/AS:295882940534784@1447555398016/Difference-between-static-and-dynamic-allocation.png)

Sources:

[Dynamic Memory Allocation: Role in Memory Management](https://www.researchgate.net/figure/Difference-between-static-and-dynamic-allocation_fig2_265166374)

[Stack Overflow](https://stackoverflow.com/questions/8385322/difference-between-static-memory-allocation-and-dynamic-memory-allocation)