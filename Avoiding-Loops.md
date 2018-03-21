
One drawback of using loops is that everything you put in a loop will have to be excucted for every loop iteration. A way to speed up loops is by remove the looping structure altogether[1]. The "map" function is one great way to avoid using loops.

##### What is a forEach()?
A forEach executes a provided function once for each array element.
##### What is a map()?
A Map creates a new array with the results of calling a proficed function on every element in the calling array.

The difference between a forEach and a map is that a forEach iterates over a list and applies some operation with side effects to each list member[3]. Whereas a map itereates over a list, transforms each member of that list and returns another list of the same size with the transformed members[4].

### Example
For example if we wanted to add 1 to each element in the below array we can use both forEach and map.
```javaScript
var arr = [1,2,3,4,5];
```
#### ForEach
```javaScript
arr.forEach((num, index) => {
    return arr[index] = num + 1;
});
// The result would be: arr = [2,3,4,5,6]

```
#### Map
```javaScript
var adding = arr.map(num =>{
     return num + 1;
});
\\ The result would be: adding = [2,3,4,5,6]
```
### Speed difference
Brandon Morelli did a similar test where he doubled the elements in the array, his results showed how much faster maps were compared to forEach[5].

![alt text](https://cdn-images-1.medium.com/max/880/1*aVOlJ0l02ymgVrQ8axIBrQ.png)


#### References:

[1] [Python Loop Performance](https://cdn-images-1.medium.com/max/880/1*aVOlJ0l02ymgVrQ8axIBrQ.png)


[2] [Sitepoint](https://www.sitepoint.com/quick-tip-stop-writing-loops-start-thinking-with-maps/)

[3] [What is a forEach](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)

[4] [What is a map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

[5] [Brandon test](https://cdn-images-1.medium.com/max/880/1*aVOlJ0l02ymgVrQ8axIBrQ.png)