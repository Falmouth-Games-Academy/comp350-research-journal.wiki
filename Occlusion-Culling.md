Occlusion culling is a method of optimisation where the scene does not render in images that cannot be seen by the camera. An example of this is if the camera is looking at a cup against a wall, the area of the wall which has been blocked by the cup would not be rendered. This reduces the number of objects drawn in a scene and is very popular for mobile devices [1,3], more on [[Mobile device optimisation]] here.

Modern graphics engines will draw objects which are furthest from the camera first and then work its way towards the camera location drawing closer objects over further away objects, this is called overdraw [4]. Unity and Unreal offer the ability for occlusion culling with some manual setup[2,4]. Note that occlusion culling is similar but not the same as frustum culling, which deals with objects out of the cameras viewing arc.

Occlusion culling requires two steps. First, for a given viewpoint, we must select a small set of good occluders to use. Second, given good occluders, we must use them to cull away occluded portions of the scene [7].

![Visibility culling techniques](https://www.researchgate.net/profile/Yiorgos_Chrysanthou/publication/2440562/figure/fig1/AS:279806554984453@1443722489691/Three-types-of-visibility-culling-techniques-1-View-Frustum-Culling-2-back-face.png "Visibility culling techniques") [8]

Also see [[Back Face Culling]].

## Z-Culling

Visibility determination can be performed using the z-buffer algorithm: 

```
First of all, initialize the depth of each pixel.
i.e,  d(i, j) = infinite (max length)
Initialize the color value for each pixel 
as c(i, j) = background color
for each polygon, do the following steps :

for (each pixel in polygon's projection)
{
    find depth i.e, z of polygon
    at (x, y) corresponding to pixel (i, j)
    
    if (z < d(i, j))
    {
        d(i, j) = z;
        c(i, j) = color;
    }
}
```
[5]

As this algorithm must examine every triangle in the input scene, z-buffering can consume a significant fraction of graphics processing. One way to avoid needlessly processing invisible portions of the scene is to use an occlusion culling algorithm to discard invisible polygons early in the graphics pipeline [6]. The graphics pipeline of Unity follows the structure suggested by [6]. In Unity, only objects that are visible get sent to the render[9]. From this, we can assume that in Unity Occlusion culling is done on the CPU, not the GPU. The problem with CPU based occlusion culling is CPUs cannot do rasterisation as fast as GPUs[10] however, the common issue with GPU based occlusion culling is syncing the data from the GPU back to the CPU[10]. A development blog by Bazhenovc[11] details a way to overcome this by using a method called reprojection. Reprojection uses depth buffer values from previous frames to cull objects from the current frame[11]. However, this can create visual errors when trying to render a fast moving camera. 

Consideration should also be given as to when z-testing or occlusion culling is performed. If this is one of the final steps of the pipeline, then other graphics processing, like shading or texture mapping, will have wasted computation time on invisible portions of the scene [6].



[1] Gamasutra, [Occlusion culling algorithms](http://www.gamasutra.com/view/feature/131801/occlusion_culling_algorithms.php), accessed on 5th Febuary 2019.

[2] Unreal Engine documentation, [Visibility culling](https://docs.unrealengine.com/en-us/Engine/Rendering/VisibilityCulling), accessed on 5th Febuary 2019.

[3] Arm, [What is occlusion culling](https://developer.arm.com/graphics/resources/faqs), accessed on 6th February 2019.

[4] Unity, [Occlusion Culling](https://docs.unity3d.com/Manual/OcclusionCulling.html), accessed on 6th February 2019.

[5] geeksforgeeks, [Z-Buffer or Depth-Buffer method](https://www.geeksforgeeks.org/z-buffer-depth-buffer-method/), accessed on 8th February 2019.

[6] Coorg, Satyan, and Seth Teller. ["Real-time occlusion culling for models with large occluders."](https://www.cs.princeton.edu/courses/archive/spring01/cs598b/papers/coorg97.pdf) *Proceedings of the 1997 symposium on Interactive 3D graphics*. ACM, 1997.

[7] Hudson, Tom, et al. ["Accelerated occlusion culling using shadow frusta."](https://wwwx.cs.unc.edu/~geom/papers/documents/technicalreports/tr96052.pdf) *Proceedings of the thirteenth annual symposium on Computational geometry*. ACM, 1997.

[8] Cohen-Or, Daniel, et al. ["A survey of visibility for walkthrough applications."](https://www.researchgate.net/publication/2440562_A_Survey_of_Visibility_for_Walkthrough_Applications) *IEEE Transactions on Visualization and Computer Graphics* 9.3 (2003): 412-431.

[9]https://docs.unity3d.com/Manual/OcclusionCulling.html

[10]https://interplayoflight.wordpress.com/2017/11/15/experiments-in-gpu-based-occlusion-culling/

[11]https://bazhenovc.github.io/blog/post/gpu-driven-occlusion-culling-slides-lif/