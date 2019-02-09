> There is no doubt that the grail of efficiency leads to abuse. Programmers waste enormous amounts of time thinking about, or worrying about, the speed of noncritical parts of their programs, and these attempts at efficiency actually have a strong negative impact when debugging and maintenance are considered. __We *should* forget about small efficiencies, say about 97% of the time: premature optimization is the root of all evil.__

> Yet we should not pass up our opportunities in that critical 3%. A good programmer will not be lulled into complacency by such reasoning, he will be wise to look carefully at the critical code; but only *after* that code has been identified. It is often a mistake to make a priori judgments about what parts of a program are really critical, since the universal experience of programmers who have been using measurement tools has been that their intuitive guesses fail. After working with such tools for seven years, I've become convinced that all compilers written from now on should be designed to provide all programmers with feedback indicating what parts of their programs are costing the most; indeed, this feedback should be
supplied automatically unless it has been specifically turned off.

Donald E. Knuth [7]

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

## Profiling in Unreal Engine

Profiling in Unreal Engine is done separately for the CPU and GPU.

The GPU profiler is useful for artists optimisation. Typing ProfileGPU into the console shows what is causing a GPU bottleneck e.g. static lights or shadows. Which can then be optimised accordingly to get rid of the bottleneck[5].

The CPU profiler is incredibly useful for designers and artists as well as programmers. The CPU profiler checks for draw calls created by 3D objects, this is what designers and artists should keep an eye on. Where as programmers can concentrate on the game stats such as Blueprint time and tick time[6].

## References 
[1] https://en.wikipedia.org/wiki/Profiling_(computer_programming)

[2] https://docs.unity3d.com/Manual/BestPracticeUnderstandingPerformanceInUnity1.html

[3] https://stackify.com/what-is-code-profiling/

[4] https://engineering.riotgames.com/news/profiling-measurement-and-analysis

[5] https://docs.unrealengine.com/en-US/Engine/Performance/GPU

[6] https://docs.unrealengine.com/en-us/Engine/Performance/CPU

[7] Knuth, Donald E. ["Structured Programming with go to Statements."](http://cowboyprogramming.com/files/p261-knuth.pdf) *ACM Computing Surveys (CSUR)* 6.4 (1974): 261-301.
