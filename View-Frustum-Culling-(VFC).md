### What is a frustum?

A frustum consists of six planes, where two are parallel to each other. For orthogonal viewing, the frustum is a box and in the case of perspective viewing, as seen below, the frustum is a truncated pyramid [7].
![Frustum](https://upload.wikimedia.org/wikipedia/commons/thumb/0/02/ViewFrustum.svg/1200px-ViewFrustum.svg.png)

Frustum culling is the process of removing objects which are outside the cameras viewing arc, this reduces the number of polygons and objects present in a scene; speeding up load times and minimising CPU traffic [1]

![Frustum culling](http://www.lighthouse3d.com/wp-content/uploads/2011/04/culling.gif)

In this image, you can see that the green and yellow images are loaded, while the red images do not get loaded after being culled using viewing frustum techniques. [2] The red objects are not rendered due to more of the shape being outside the arc than in.
The green sphere, although not visible to the camera, is still loaded in which results in unnecessary CPU memory being taken up. This can be rectified by using Frustum culling in conjunction with something like [Occlusion culling](https://github.com/Falmouth-Games-Academy/comp350-research-journal/wiki/Occlusion-Culling) and [Back Face Culling](https://github.com/Falmouth-Games-Academy/comp350-research-journal/wiki/Back-Face-Culling).

## Methods of Frustum Culling

### AABB & OBB methods

Frustum Culling can be performed in several different ways but all methods require an approximation of the object in world space. That is to say, a sphere or cube can be used to approximate whether a shape is in the camera's frustum or not. There are different kinds of boxes: world axis aligned (AABB) and aligned according to the local object's axis (OBB) as well as spherical primitives [1][3].

![Frustum culling](http://www.wizards-laboratory.com/articles/bounding_primitives.png)

As you can see the OBB bounding box is a much better approximation of the shape and thus a more precise culling, but it also requires is also performs much worse than the AABB bounding box [1].

### Streaming SIMD Extensions (SSE)
Another Approach is SSE (Streaming SIMD Extensions) [5]. SSE includes in its architecture eight 128 bit registers and set of instructions to perform any operations on them. With this approach, 4 different objects are assessed at once, meaning that, theoretically this will give a 4x increase in performance, However, it appears that SSE actually gives a 3x increase [1]. As you can see the OBB bounding box is a much better approximation of the shape and thus a more precise culling, but it also requires is also performs much worse than the AABB bounding box [1]. If we then split this task across multiple cores using multi-threading we can actually achieve up to roughly an 8x increase in performance [1].

### Origins of VFC
Study and research into User view and culling has been going on since the beginning of computer graphics and video games, it has been argued that the first development of an optimised VFC method was in 1976 by J. H. Clark [6] using a scene hierarchy. Mel Slater and Yiorgos Chrysanthou [8] have developed a VFC probabilistic caching scheme which is significantly faster but in some cases produces unacceptable errors.


### Why is VFC important?
Frustum culling's importance has grown in recent years as large open world games have grown in prominence. This is because more assets are required to create these bigger worlds, which can often massively decrease the performance of the game. The best way to avoid the massive rendering overheads of the larger worlds is to simply avoid rendering anything outside of the player's view. However, it should be noted that things that are concealed from the player, but that are still in the frustum will still be rendered [4]. This is where techniques like [[Occlusion Culling]] and [[Back Face Culling]] further reduce the rendering overheads.


[1] https://www.gamedev.net/articles/programming/general-and-gameplay-programming/frustum-culling-r4613/

[2] http://www.lighthouse3d.com/tutorials/view-frustum-culling/

[3] http://old.cescg.org/CESCG-2002/DSykoraJJelinek/

[4] https://www.oreilly.com/library/view/unity-ios-essentials/9781849691826/ch02s04.html

[5] https://www.intel.co.uk/content/www/uk/en/support/articles/000005779/processors.html

[6] Sunar, M.S., Zin, A.M. and Sembok, T.M., 2008. Improved View Frustum Culling Technique for Real-Time Virtual Heritage Application. IJVR, 7(3), pp.43-48.

[7] Assarsson, U. and Moller, T., 2000. Optimized view frustum culling algorithms for bounding boxes. Journal of graphics tools, 5(1), pp.9-22.

[8] Mel Slater and Yiorgos Chrysanthou. View Volume Culling Using a Probabilistic Caching Scheme. In Proceedings of the ACM Symposium on Virtual Reality Software and Technology, pages 71-78, 1997.


