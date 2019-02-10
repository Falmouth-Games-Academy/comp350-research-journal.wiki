To draw a game object the engine issues a draw call to the graphics API. Draw calls are expensive performance wise, the fewer calls the better, which is where batching comes into play. There are two types of batching, dynamic batching (used for small moving objects), and static batching (used for static objects which are not moving).

## Dynamic batching
Dynamic batching is...

## Static batching
Static batching is an optimisation that reduces draw calls for static game objects that share the same material. It works by grouping together the static game objects and building one shared vertex and index buffer for them. Compared to using dynamic batching, it will improve CPU performance since it doesn't transform vertices on the CPU, however, it uses more memory [1]. A drawback of static batching is that if any part of the static group of objects is visible the whole group will be rendered, which could impact the performance quite a lot [2]. Sometimes static batching is not worth using because the memory cost will be too high, for example making the trees static in a forest level would use a lot of memory [1].

## References
[1] https://docs.unity3d.com/Manual/DrawCallBatching.html

[2] https://www.unity3dtips.com/unity-batching-dynamic-vs-static/