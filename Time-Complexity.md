# Time Complexity
## What is Time Complexity
Time Complexity is a concept in computer science that deals with the quantification of the amount of time taken by a set of code or algorithm to process or run as a function of the amount of input [[1]](https://www.techopedia.com/definition/22573/time-complexity). In most cases when talking about Time Complexity the term refers not to the time that passes while the program is running, but instead refers to the number of times a statement is performed [[2]](https://www.geeksforgeeks.org/understanding-time-complexity-simple-examples/).

To describe the time complexity of a given program or function we use [[Big O Notation]].

## Finding the Time Complexity

To measure the time complexity of a program we it's entirely possible to use the running time of the program however this can be very misleading, the reason that it is misleading is that not all machines have equal processing power and therefore would give too much variance to be reliable for measuring time complexity.

To ensure that time complexity can be measure reliable without external factors such as computational time, an alternate method is required while it's possible to calculate the number of times an operation is carried out this is difficult and in some cases unnecessary. Instead it's more beneficial to identify the most important operation with the program, this is refereed to as the **_basic operation_**. [[3]](http://dspace.fue.edu.eg/xmlui/bitstream/handle/123456789/3675/10572.pdf?sequence=1) The basic operation should be the operation contributing the most to the total running time of the program, once found if you calculate the total number of times the basic operation is executed.



# Reference
[1] https://www.techopedia.com/definition/22573/time-complexity

[2] https://www.geeksforgeeks.org/understanding-time-complexity-simple-examples/

[[3]](http://dspace.fue.edu.eg/xmlui/bitstream/handle/123456789/3675/10572.pdf?sequence=1) - Levitin, A., 2012. Introduction to the design & analysis of algorithms. Boston: Pearson,.