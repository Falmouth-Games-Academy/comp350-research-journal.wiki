## Unreal

Amongst the unreal tools are also a Graphics Processing Unit (GPU) profiler, and a asset statistics sheet, there are more ways to get an overview of what is happening in the engine which shall be covered in this journal. The main point of this journal is to provide a foundation for optimising a game within the unreal engine providing both about the tool and how to use it.
	
### Optimisation in Unreal

The first step is to find the bottleneck and see whether its in the Central Processing Unit (CPU) or GPU or in the Game (Your Code). Unreal provides a command which displays statistics `stat.unit`, the Frame and GPU are very close in value, this means that the bottleneck is the GPU. If it were the CPU then the Draw would be close, and if its your code then the Game will be. The best way to discover which this is is by launching a release build of the game and typing the command, then noting the values. Once you have discovered the bottleneck then the next move is to use the appropriate profiler to fix the issue.

![](https://cdn2.unrealengine.com/blog/Performance1-131x85-163052851.png)

### CPU Profiling
Being CPU bound means that there are too many draw calls, this is an issue that artists can help overcome by combining multiple assets into one larger asset. Having multiple instances of the same material can increase the draw time and can be resolved by using a material instance. The CPU render thread also handles processing objects, GPU commands and graphics drivers.

### Code Optimisation
Another way you can be CPU bound is in the game thread in this instance using the session frontend profiler will give you an idea of where the CPU is begin slowed. To begin finding this a use of the command `stat startfile` when running the game and then `stat stopfile` when the game has been run for a period of time. This action will record and save data from the game which can then be opened in the session frontend window and inspected. This is related to the games code, which in itself can be a maze to find the issue, one common pitfall is the `FTickFunctionTask` which is the tick for every actor and component with one. Reducing the number of actors that tick or introducing a delay to tick triggers can help reduce this issue.

![](https://docs.unrealengine.com/portals/0/images/Engine/Performance/Profiler/ProfilierUI.png)

1. The **Connected Session** and **Session Information** window - used as the session to obtain the stats data.

2. The **Main Toolbar** window - contains basic global functionality.

3. The **Data Graph Full** window - provides a full view of the graphical presentation of stats.

4. The **Data Graph** window - is the graphical presentation of the stats.

5. The **Filter** and **Presets** window - contains all stats and groups (user can filter and sort these stats and groups).

6. The **Event Graph** window - shows the selected frame or frames as the event graph.

### GPU Profiling
The GPU profiler shows the user how much each rendered object uses during runtime, this can allow thw user to quickly identify any cost for the various passes. There are two types of GPU profilers in Unreal, one mouse based UI and one text version.

![](https://docs.unrealengine.com/portals/0/images/Engine/Performance/GPU/ProfileGPU.png)
![](https://docs.unrealengine.com/portals/0/images/Engine/Performance/GPU/GPU_Stats.png)

To access the GPU text profiler just type the command `stat.gpu` and a wall of text will appear ingame as seen in image 2. Using the same `stat start/stopfile` command you can load the ingame GPU information into the frontend tool for reviewing.

## Memory Management in Unreal Engine 4
The issue with poor memory management is while the project will still compile and run as intended it may be subject to slow or poor performance such as long loading times due to unmanaged memory. The console command to create a full dump of memory usage is: `memreport –full` doing this in the console will create a .memreport file in your `Saved\Profiling\MemReports`. The dumps are read in kilobytes, the largest files are taking up the most resources thus slowing down your project.



Sources:
* [Unreal 4 Optimisation With Intel](https://software.intel.com/en-us/articles/unreal-engine-4-optimization-tutorial-part-1 )
* [General Profiling](https://docs.unrealengine.com/en-us/Engine/Performance )
* [Livetraining](https://www.youtube.com/watch?v=U0p8EY07_mc )
* [Find your Bottleneck](https://www.unrealengine.com/en-US/blog/how-to-improve-game-thread-cpu-performance )
* [GPU Bottleneck](https://docs.unrealengine.com/en-us/Engine/Performance/GPU )
* [CPU Bottleneck](https://docs.unrealengine.com/en-us/Engine/Performance/CPU )
* [Memory Management](https://blog.fatedgame.com/2015/10/22/memory-management-in-ue4/)