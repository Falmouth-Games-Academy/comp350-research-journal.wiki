Occlusion culling is a method of optimisation where the scene does not render in images that cannot be seen by the camera. An example of this is if the camera is looking at a cup against a wall, the area of the wall which has been blocked by the cup would not be rendered. This reduces the number of objects drawn in a scene and is very popular for mobile devices [1,3], more on [[Mobile device optimisation]] here.
Modern graphics engines will draw objects which are furthest from the camera first and then work its way towards the camera location drawing closer objects over further away objects, this is called overdraw [4]. Unity and Unreal offer the ability for occlusion culling with some manual setup[2,4]. Note that occlusion culling is similar but not the same as frustum culling, which deals with objects out of the cameras viewing arc.


[1] Gamasutra, [Occlusion culling algorithms](http://www.gamasutra.com/view/feature/131801/occlusion_culling_algorithms.php), Accessed on 05 Febuary 2019.

[2] Unreal Engine documentation, [Visibility culling](https://docs.unrealengine.com/en-us/Engine/Rendering/VisibilityCulling), Accessed on 05 Febuary 2019.

[3] Arm,[What is occlusion culling](https://developer.arm.com/graphics/resources/faqs) Accessed 6th February

[4] Unity, [Occlusion Culling](https://docs.unity3d.com/Manual/OcclusionCulling.html) Accessed 6th February