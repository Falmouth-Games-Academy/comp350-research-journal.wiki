Back Face culling is the process of determining which parts of the polygon in the scene are facing towards the camera origin. The faces of the polygon which are not facing the cameras origin location do not need to be rendered, and can therefore be 'culled', thus saving computation time and memory traffic. Since we know half of the faces of a shape face away from the camera, this reduces the load amount of objects by 50%.

[1]https://en.wikipedia.org/wiki/Back-face_culling
[2]http://glasnost.itcarlow.ie/~powerk/GeneralGraphicsNotes/HSR/backfaceculling.html
[3]https://www.gamasutra.com/view/feature/3366/a_compact_method_for_backface_.php?print=1