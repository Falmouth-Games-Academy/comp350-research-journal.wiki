## Profiler:
Unity had a built in profiler tool which available from the tool bar in unitys menu system. The profiler can be run at the same time as the game and it shows a breakdown of performance across various catagories over time. Running the profiler over a long period of time is suggested because it allows users to see the peaks and troughs of the graph representing performance. With the graph users want it to remain steady and have as few peaks as possible.
Users can also save the data from unity to go back and reference.
This ties into the optimisation workflow of profiling to find and issue, making a change and then profiling again to check. These changes can be compared to previous saved profiling runs.
![Profiler](https://docs.unity3d.com/351/Documentation/Images/manual/Profiler-0.jpg)

## Strings:
In C# strings are asigned to the heap and are immutable so when a String is modified it is actually creating a new String.  Microsoft's official documentation on Strings in C# suggests only using String for short Strings or for when the String will need to be searched through.  
Outside of those cases Microsoft recommend using StringBuilders. Similarly Unity refer the C# strings as inefficient and suggest using their own replacements for the String search functions as they are more efficient. Strings in C# are a reference type not a value type which is why it is allocated to the heap. Strings can also not be manipulated once they are created so instead new strings are created each time one changes.

Gotseva compares Strings and StringBuilders for a number of different operations such as insert, remove, and replace. She tested each version 10 million times. Her results found that Strings are better when the whole String is being replaced but for insert StringBuilder cost less.  This suggests that for Unity optimisation StringBuilders are more efficient.  


## Co-routines:
 Co-routines can be used for optimization as instead running code in Update it can be run in a co-routine where it can be updated less frequently.  A potential optimization issue with  Co-routines is that the use of "new WaitForSeconds()", which is used to set the delay, creates garbage. If there are many objects updating using co-routines this can create a lot of garbage which effects performance. A solution is to cache "new WaitForSeconds()" to be reused in every update, this stops a new object from being created every time and reduces garbage collection. 

```c#
 // Example of a coroutine being used to update AI in a game
    public override void 
    {
        StartCoroutine(UpdateBehaviourTree());
    }

    public override IEnumerator UpdateBehaviourTree()
    {
        while (true)
        {
            yield return behaviourTreeDelay;
            UpdateNode();
        } 
    }
```
## Draw Call Reduction  
In Unity every GameObject on screen requires Unity to issue a Draw Call to the GPU to render it on screen. This is a resource intensive action and therefore Unity's official documentation suggest a couple of methods to optimise this. Gesota claims that the average desktop computer can handle between 50 to 500 draw calls per frame, however that article is from 2016 so those numbers may have changed now.  

One method is to combine objects to create larger meshes which requires less draw calls. This method was used by Ling et al when optimising their virtual campus created in Unity.  They say after finalising their models they reduced the model number and claim to have greatly improved the operating speed of there game.



## References: 
[1: Unity documentation on profiling](https://docs.unity3d.com/Manual/ProfilerWindow.html)   
[2: Blog post by Andrew Fray on Unity memory optimisation](https://andrewfray.wordpress.com/2013/02/04/reducing-memory-usage-in-unity-c-and-netmono/)  
[3: An Investigation of String and String Builder Classes in C#](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.683.8611&rep=rep1&type=pdf)
[4: Blog post by Twisted Oak Studios on Coroutines in Unity](http://twistedoakstudios.com/blog/Post83_coroutines-more-than-you-want-to-know)   
[5: Unity Documentation on coroutines](https://docs.unity3d.com/Manual/Coroutines.html)   
[6: Documentation on Draw Calls by Unity](https://docs.unity3d.com/Manual/DrawCallBatching.html)
[7]:garbage collection unity, https://unity3d.com/learn/tutorials/topics/performance-optimization/optimizing-garbage-collection-unity-games 