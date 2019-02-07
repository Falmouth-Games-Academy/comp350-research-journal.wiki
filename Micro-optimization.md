# Micro-Optimization
Micro Optimizations are the process of meticulous tuning of small sections of code in order to address a perceived deficiency in some aspect of its operation (excessive memory usage, poor performance, etc.) [[1]](https://www.codeproject.com/Articles/825636/The-Importance-of-Useless-Micro-optimization) . 

This process of optimizing small sections to reduce the amount of operations performed by the CPU is often a topic of much debate. For example in this thread [[2]](https://stackoverflow.com/questions/3470990/is-micro-optimization-worth-the-time) which gives an example:

```
// Original 
is_array($array)
``` 
```
// Optimization
$array === (array) $array
```
The user also asks when micro-optimizations are worthwhile. The top answer argues that this type of optimization is only worthwhile when there is evidence of a performance bottleneck. However the next user argues that the example optimization is over 7 times faster than the original line, however this is only 0.000001 seconds faster. Therefore this type of micro-optimization is only worthwhile doing if the example line of code is run hundreds of thousands of times. 



## References
[1] https://www.codeproject.com/Articles/825636/The-Importance-of-Useless-Micro-optimization

[2] https://stackoverflow.com/questions/3470990/is-micro-optimization-worth-the-time