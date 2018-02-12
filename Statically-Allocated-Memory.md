Statically Allocated Memory is when a variable is declared st the begining of a program, Global and Static variables fall into this category.

```c++
#include "myclass.h"

int x = 5; // declaration and definition of my global variable.

void func()
{
    static int y = 5; // declaration and definition of a static variable.
}