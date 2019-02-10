# Compression

In the field of computer science, compression is the act of encoding data so that the data can still be represented in fewer bits than before[1]. Compression usually comes in one of two flavours, *Lossy* or *Lossless*. Lossy compression reduces bits by the removal of information that is deemed "less important" [2]. Lossless compression works by identifying statistically redundant data and removing it[1]. 

## Image Compression
One common area where compression is used widely is with image storage. More specifically images stored and shared on the web. *J. H. Pujar and L. M. Kadlaskar*[2] state compressing images can reduce the cost of storage and transmission. While compression may save money, using lossy compression methods on data such as images may create some backlash from users[3].

## Audio Compression
There are several reasons why compression is of importance when handling audio files. Firstly, audio files can be very large meaning they can greatly increase the required disk space for a project. Secondly, they often need to be played at a moments notice during gameplay. It is probably best that the larger background music files be compressed and shorter clips such as voice lines, be kept native. Doing it this way means that they don't have to be decompressed at runtime thus reducing negative hits to performance. Games created within Unity on mobile devices can only decompress one audio stream at a time, and trying to decompress multiple files at one time can be extremely taxing[4]

# References 
[1] O. A. Mahdi, M. A. Mohammed, and A. J. Mohamed, “Implementing a novel approach an convert audio compression to text coding via hybrid technique,” International Journal of Computer Science Issues (IJCSI), vol. 9, no. 6, p. 53, 2012.

[2] J. H. Pujar and L. M. Kadlaskar, “A new lossless method of image
compression and decompression using huffman coding techniques.”
Journal of Theoretical & Applied Information Technology, vol. 15, 2010.

[3]https://lifehacker.com/why-facebook-makes-your-images-look-like-crap-and-how-1727836324

[4]https://paladinstudios.com/2012/07/30/4-ways-to-increase-performance-of-your-unity-game/