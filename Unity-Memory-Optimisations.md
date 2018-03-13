## Strings:
In C# string cannot be edited and are assigned to the heap. 
Instead a StringBuilder can be used....

[1: Blog post by Andrew Fray on Unity memory optimisation](https://andrewfray.wordpress.com/2013/02/04/reducing-memory-usage-in-unity-c-and-netmono/)


## Co-routines:
 Co-routines can be used for optimization as instead running code in Update it can be run in a co-routine where it can be updated less frequently.  A potential optimization issue with  Co-routines is that the use of "new WaitForSeconds()", which is used to set the delay, creates garbage. If there are many objects updating using co-routines this can create a lot of garbage which effects performance. A solution is to cache "new WaitForSeconds()" to be reused in every update, this stops a new object from being created every time and reduces garbage collection.  
[2: Blog post by Twisted Oak Studios on Coroutines in Unity](http://twistedoakstudios.com/blog/Post83_coroutines-more-than-you-want-to-know)