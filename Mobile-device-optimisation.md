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

### UE4 tri count

There are certain restrictions on the mesh types supported on mobile platforms due to the hardware.
All mesh types can have up to 65k vertices due to the lack of 32 bit index support on mobile hardware. Skeletal Meshes can have up to 75 bones. Even in editor.

Textures can only be a maximum size of 2048 in either dimension as this is the largest size allowed by the PVR compressor.
Texture sizes need to be a power of 2 (i.e. 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, or 2048).
You can have non-square textures like 512 x 64, just as long as the size remains a power of 2.
You should use square textures whenever possible as they make more efficient use of memory.

Although non pot textures are accepted into the build, the device will convert them into pot at runtime, meaning greater overead and toring every non pot image twice. Once for the original, and again for the copy.

particle effects

transparent textures

[[Occlusion culling]]

Per device settings
