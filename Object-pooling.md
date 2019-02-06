# Object Pooling
Object pooling is a design pattern which aims to reduce the expense caused by the acquisition and release of resources through recycling old resources that are no longer needed.

The pooling design pattern is often used as a way to combat the poor performance that can occur from rapid memory allocation and deallocation[2]. Allocating all of the objects before gameplay starts and removing them when all of the gameplay is over removes the potential for lag spikes caused by memory allocation/deallocation. 


# Unity Object Pooling
A user on the stack overflow thread [3] called 'Fattie' claims that pooling was made redundant in Unity since an update to the engine in 2014. Unity users in a separate thread [4] point out that even with the update, there is still memory being allocated/deallocated even if it is done more efficiently. The contributors of [4] still recommend using the pooling design pattern in a situation where there are many objects being spawned and destroyed.

 SHould be used on mobile because mobile phones are bad at allocating/deallocating memory see [[Mobile device optimisation]] for more.




[1]http://www.kircher-schwanninger.de/michael/publications/Pooling.pdf

[2]https://www.raywenderlich.com/847-object-pooling-in-unity

[3]https://stackoverflow.com/questions/37847848/unity-need-to-reset-a-pooled-object-on-return-to-pool-perhaps-using-scriptable

[4]https://forum.unity.com/threads/is-object-pooling-redundant.453205/