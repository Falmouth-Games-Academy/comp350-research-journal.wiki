## Strings:
In C# strings are asigned to the heap and are immutable so when a String is modified it is actually creating a new String.  Microsoft's official documentation on Strings in C# suggests only using String for short Strings or for when the String will need to be searched through.  
Outside of those cases Microsoft recommend using StringBuilders. Similarly Unity refer the C# strings as inefficient and suggest using their own replacements for the String search functions as they are more efficient.

Gotseva compares Strings and StringBuilders for a number of different operations such as insert, remove, and replace. She tested each version 10 million times. Her results found that Strings are better when the whole String is being replaced but for insert StringBuilder cost less.  This suggests that for Unity optimisation StringBuilders are more efficient.  

[1: Blog post by Andrew Fray on Unity memory optimisation](https://andrewfray.wordpress.com/2013/02/04/reducing-memory-usage-in-unity-c-and-netmono/)  
[2: An Investigation of String and String Builder Classes in C#](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.683.8611&rep=rep1&type=pdf)


## Co-routines:
 Co-routines can be used for optimization as instead running code in Update it can be run in a co-routine where it can be updated less frequently.  A potential optimization issue with  Co-routines is that the use of "new WaitForSeconds()", which is used to set the delay, creates garbage. If there are many objects updating using co-routines this can create a lot of garbage which effects performance. A solution is to cache "new WaitForSeconds()" to be reused in every update, this stops a new object from being created every time and reduces garbage collection.  

[3: Blog post by Twisted Oak Studios on Coroutines in Unity](http://twistedoakstudios.com/blog/Post83_coroutines-more-than-you-want-to-know)