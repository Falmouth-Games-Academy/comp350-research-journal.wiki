Frustum culling is the process of removing objects which are outside the cameras viewing arc, this reduces the amount of polygons and objects present in a scene; speeding up load times and minimising CPU traffic [1]

![Frustum culling](http://www.lighthouse3d.com/wp-content/uploads/2011/04/culling.gif)

In this image you can see that the green and yellow images are loaded, while the red images do not get loaded after being culled using viewing frustum techniques. [2] The red objects are not rendered due to more of the shape being outside the arc than in.
The green sphere, although not visible to the camera, is still loaded in which results in unnecessary CPU memory being taken up. This can be rectified by using Frustum culling in conjunction with something like [Occlusion culling](https://github.com/Falmouth-Games-Academy/comp350-research-journal/wiki/Occlusion-Culling) and [Back Face Culling](https://github.com/Falmouth-Games-Academy/comp350-research-journal/wiki/Back-Face-Culling). Many major titles make good use of frustrum culling to help optomise their games. One example would be Horizon Zero Dawn,

![HZDFrustrum](https://i.kinja-img.com/gawker-media/image/upload/s--O05ZIUpU--/c_scale,fl_progressive,q_80,w_800/ucoln8kedwfglsrlxvm5.mp4)

[1] https://www.gamedev.net/articles/programming/general-and-gameplay-programming/frustum-culling-r4613/
[2] http://www.lighthouse3d.com/tutorials/view-frustum-culling/
