
Memory Alignment is the practice of purposely structuring memory to in order to increase the read speed of an object there are several ways to achieve this such as placing an object in a position of memory dividable by it's size and ordering objects in classes or structs. The consequences of misalignment can lead to the read time of an object to double in size.

One methods of making objects align includes padding structs or classes with extra data to make sure the contained objects fit inside a certain pattern as to align them in a memory position of being dividable by it's own size and allows easier use of SSE by the compiler as the chunks of memory are easier to cache.The only drawback comes with the additional cost of memory usage as your essentially leaving gaps in your data.

Different OS's have different general stack alignment's also such as OSX having a 16 byte stack and windows having a 4 byte stack.

![alt text](https://github.com/Alli1223/comp350-research-journal/blob/master/images/memory-alignment.png?raw=true "Memory Alignment")

[GoodLink](https://wr.informatik.uni-hamburg.de/_media/teaching/wintersemester_2013_2014/epc-14-haase-svenhendrik-alignmentinc-paper.pdf)