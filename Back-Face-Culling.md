Back Face culling is the process of determining which parts of the polygon in the scene are facing towards the camera origin. The faces of the polygon which are not facing the cameras origin location do not need to be rendered, and can therefore be 'culled', thus saving computation time and memory traffic. Since we know half of the faces of a shape face away from the camera, this reduces the load amount of objects by 50%, and can improve performance in real world applications up to 20%[3]

The effects of backface culling on the Frames Per Second (FPS) can be seen in the images below.

This is a graphical object which has not gone through the process of Back Face Culling.
![NoBackFace](https://i.imgur.com/FVR0OOD.jpg "Back Face Disabled")

This is the same graphical object after Back Face Culling.
![BackFaceCulling](https://i.imgur.com/K42Kk67.jpg "Back Face Enabled")

As you can see the FPS of the object in the second image is higher than the first, illustrating the efficacy of Back Face Culling. The above example uses FPS to measure the performance of the demo, Tony Albrecht [4] recommends using ms per frame instead, read more at [[Measuring Performance]]. 

[1]https://en.wikipedia.org/wiki/Back-face_culling
[2]http://glasnost.itcarlow.ie/~powerk/GeneralGraphicsNotes/HSR/backfaceculling.html
[3]https://www.gamasutra.com/view/feature/3366/a_compact_method_for_backface_.php?print=1
[4]https://engineering.riotgames.com/news/profiling-measurement-and-analysis