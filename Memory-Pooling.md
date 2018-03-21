## What is memory pooling? 
Memory pooling is the act of allocating free space to subsystems of a program before the subsystems are created effectively cutting the memory you have access to into chunks before the program runs.

## Why is it useful?
The use of memory pooling is very useful for several reasons, including, control on how much memory a system is using, knowing when to remove objects that may be used later but can be recreated if the system is running out of memory, more easily managing padding and debugging memory leaks. memory pooling the execution time to remain the same when allocating memory.

## Disadvantages of memory pooling
memory pooling does have to be made specifically for each application which uses them. This can mean more work and work that may be to advanced for less knowledgeable programmers. 

## Object Pooling
Fragmentation can cause a lot of problems in a game where objects are being created and destroyed multiple times throughout. Especially in game consoles where memory can be a lot more limited than PC [1]. Fragmentation is where the program requests blocks of memory, these blocks are allocated in chunks. When finished with a part of the chunk, it can then be freed up for later allocation. These chunk sizes can vary, and although the total memory might be large, over time of playing, the large contiguous regions become so fragmented. That eventually it may become impossible for the game to obtain a large contiguous chunk of memory. A simple solution for games which do not consist much of creating and destroying objects, would be to grab a large chunk of memory when the game begins and then don’t free it up until the game ends. When this is not possible, an object pool is the way to go. To the system, it is a big chunk of memory up at the start and not freeing it while the game is playing. But for the developers, they can allocate and deallocate at will. Creating a pool class that contains a collection of reusable objects. In this class the objects have an in use query to tell you if it is currently being used. When first loaded they are all set to not in use. When the game needs a new object, it asks the pool for one and finds a not in use, it sets it to in use and returns it. And then when the object is no longer needed it’s returned to not in use.

### Object Pooling in Unity  
Object pooling can also be used in Unity. Though in Unity it is less about memory management and more about managing garbage collection. Game Object instancing and destruction creates garbage that will trigger the garbage collector in Unity. The garbage collector can have an adverse effect on performance such as frame rate dips or memory spikes.   

## References
[1] http://www.mattnewport.com/blog/2008/03/differences-between-console-and-pc.html 