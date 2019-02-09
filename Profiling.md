In computing, profiling is a form of analysis that measures different aspects of a program, such as, the frequency and duration of function calls, the usage of particular instructions, [[Time complexity]] or [[Space Complexity]] [1]. Profiling a program to find it's hotspots is the necessary first step in optimising the performance of the program [2].

Profiling is achieved using a profiler, a tool which tracks lots of information about a program that is useful for improving the efficiency and performance of the code [3].

## Instrumented Profilers
Instrumented profilers require the programmers to add instructions to sections of the program they would like to measure. The profiler will measure the time it takes to do sections that have been marked. 

```
void Node::Update()
{
    FT_PROFILE_FN
    for(Object* obj : mObjects)
    {
        obj->Update();
    }
}
```
In this section of code, FT_PROFILE_FN creates an object that measures the time when it is created and then when it falls out of scope [4]. Instrumenting a program can sometimes cause performance differences, which can lead to inaccurate data or heisenbugs [1]. 


## References 
[1] https://en.wikipedia.org/wiki/Profiling_(computer_programming)

[2] https://docs.unity3d.com/Manual/BestPracticeUnderstandingPerformanceInUnity1.html

[3] https://stackify.com/what-is-code-profiling/

[4] https://engineering.riotgames.com/news/profiling-measurement-and-analysis