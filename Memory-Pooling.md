# Memory Pooling

## What is memory pooling? 
Memory pooling is the act of allocating free space to subsystems of a program before the subsystems are created effectively cutting the memory you have access to into chunks before the program runs.

## Why is it useful?
The use of memory pooling is very useful for several reasons, including, control on how much memory a system is using, knowing when to remove objects that may be used later but can be recreated if the system is running out of memory, more easily managing padding and debugging memory leaks.