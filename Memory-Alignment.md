
Memory Alignment is the practice of purposely structuring memory to in order to increase the read speed of an object there are several ways to achieve this such as placing an object in a position of memory dividable by it's size and ordering objects in classes or structs. The consequences of misalignment can lead to the read time of an object to double in size.

One methods of making objects align includes padding structs or classes with extra data to make sure the contained objects fit inside a certain pattern as to align them in a memory position of being dividable by it's own size and allows easier use of SSE by the compiler as the chunks of memory are easier to cache.The only drawback comes with the additional cost of memory usage as your essentially leaving gaps in your data.

Different OS's have different general stack alignment's also such as OSX having a 16 byte stack and windows having a 4 byte stack.

The image below shows an example of structuring memory to increase read speed of that object, as reading misaligned data requires bitshifting to fetch the required data.
![alt text](https://github.com/Alli1223/comp350-research-journal/blob/master/images/memory-alignment.png?raw=true "Memory Alignment")

The consequences of having misaligned data varies widely between architectures, it doesn't affect most modern hardware[1]. However with slower processors, such as in mobile or old hardware, the affect can be much larger.
Furthermore with some Advanced RISC Machines ([ARM](https://en.wikipedia.org/wiki/ARM_architecture)) and Reduced Instruction Set Computer ([RISC](https://en.wikipedia.org/wiki/Reduced_instruction_set_computer)) processors will respond with an alignment fault if an attempt is made to access misaligned data [2].

What is Memory Alignment?
Memory alignment is a technique used to efficiently execute operations. The system purpose is to limit underlying processors letting nothing go to waste, its essentially a ruleset for the CPU to follow while undergoing execution of code.

The CPU will always read at word size (4 Bytes on a 32-bit processor) without what is known as structure padding the CPU will simply recognise the structure as too big of a read, this is not true. 

`// Padding simply restructures the address boundaries to their most natural state - Padding is on by default. It inserts the following gaps into your first structure:`
`struct mystructure_A {`
    `char c;`
    `char gap_0[3]; `
    `int d;`
    `char e;`
    `char gap_1[3]; `
`} x;`
`// Packing, on the other hand prevents compiler from doing padding - this has to be explicitly requested - under GCC it's __attribute__((__packed__)), so the following:`

`struct __attribute__((__packed__)) mystructure_A {`
    `char c;`
    `int d;`
    `char e;`
`};`


// the above would produce a structure of size 6 on a 32-bit architecture.

// A note though - unaligned memory access is slower on architectures that allow it (like x86 and amd64).



[1]F. Chehimi, P. Coulton, and R. Edwards, “C++ optimizations for mobile applications,” in Consumer Electronics, 2006. ISCE’06. 2006 IEEE Tenth International Symposium on, pp. 1–6, IEEE, 2006.

[2] https://wr.informatik.uni-hamburg.de/_media/teaching/wintersemester_2013_2014/epc-14-haase-svenhendrik-alignmentinc-paper.pdf

[3] https://www.gamasutra.com/view/feature/3942/data_alignment_part_1.php?print=1
