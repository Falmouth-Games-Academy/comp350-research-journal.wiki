## What is Loop Unrolling?
Loops are one of the most common structures in programming lots of a codes execution time is spent in these types of structure and optimising them where possible is important.
Loop unrolling is process of optimising the efficiency of a function speed. It is also known as loop unwinding. It aims to achieve this by reducing the amount of branches and loop maintenance instructions.There are two types of loop unrolling static unrolling and Dynamic unrolling.
Small loops can be completely unrolled which removes the cost of updating a loop.
static Loop unrolling reduces iterations in loops  by manually carrying out a repetitive function so that there is no need for the program to keep checking the loop state. For example instead of a for loop printing text a certain number of times just doing it manually using a function is more efficient. Dynamic loop unrolling is where just-in-time compilers decide while the program is running whether to use a normal loop or utilise individual instructions. This is used in situations where the size of an array is unknown. 

## Why use loop unrolling?
Loop unrolling is a technique for optimisation. Using this technique can improve execution time for functions. Reducing how expensive loops are to run is a big part of this. Using loop unrolling also allows for dependency chains to be broken which can mean functions can be scheduled more efficiently. One benefit is also having more control over the code and when it executes. For example IF statement that exist in a loop are dependant on each other but using loop unrolling those statements are not and as a result can be executed in parallel. 

## Drawbacks to loop unrolling?
* Loop unrolling can massively impact on code readability which may make it harder to maintain, by increasing the code size. Making a code less readable is probably the biggest problem in a large team where multiple users may be working on the same code and need to be able to understand what each other have done.

* Unrolling loops can contain branches which are slow resources. You need to make sure that the loop which you are unrolling is not one with lots of branches because the code will still need to spend time and resources looking at the state of a each branch which would make loop unrolling less effective.

## Avoid Manual Loop Unrolling
If you do not like loop unrolling and wish for a tool to do it for you then the Intel Compiler is the tool for you, it can generate efficient vectorized code if a loop structure is not manually unrolled. The compiler is built with efficiency in mind. To do this you must first make the code as readable and as straightforward as possible then run the code through the compiler.


References:
[1] Loop unrolling, https://www.cs.umd.edu/users/meesh/411/website/proj01/proja/loop.html  
[2] Loop unrolling, https://www.d.umn.edu/~gshute/arch/loop-unrolling.xhtml  
[3]Compiler Optimisation, http://www.compileroptimizations.com/category/loop_unrolling.html  
[4]Advantages and Disadvatages, https://www.geeksforgeeks.org/loop-unrolling/  
[5]Loop unrolling in C,http://www.keil.com/support/man/docs/armcc/armcc_chr1359124222660.htm  
[6]Avoid Manual Loop Unrolling, https://software.intel.com/en-us/articles/avoid-manual-loop-unrolling