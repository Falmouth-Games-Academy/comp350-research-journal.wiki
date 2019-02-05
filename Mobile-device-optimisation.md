# Mobile optimisation

When designing software for mobile devices, the comparitively limited hardware specification is a key consideration 
as opposed to the far greater capabilities of a modern desktop or gaming console. Mobile devices can reach performance
bottlenecks due to memory, computational power, and rendering process. To avoid these bottlenecks, an application may need to be optimised in design, limited in execution, or have some features removed entirely.

## Memory

Unity dynamic memory allocation
e.g. dynamicHandlerBuffer allocating memory as opposed to fileStream reusing small chunks of memory
So, by accessing the data property, Unity allocates an additional 400MB of memory to pass off the byte array into the EventArg
https://thoughtbot.com/blog/avoiding-out-of-memory-crashes-on-mobile

iOS RAM cut out at half
dynamic memory allocation
[[Object pooling]]
POT textures

## CPU



## rendering

UE4 tri count
particle effects
transparent textures
[[Occlusion culling]]
