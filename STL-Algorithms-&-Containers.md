# STL Containers
The Standard template library contains a variety of different container types, as represented in the table below. Containers are objects that store data.


| Sequence      | Associative   | Other |
| ------------- |:-------------:| -----:|
| pair          | set           | bitset |
| vector        | multiset      |   valarray |
| list          | map           |     |
| slist         | multimap      |     |
| deque         | hash_set, hash_map, hash_multimap,hash_multiset      |    |



## STL Sequence Containers
### std::vector VS std::list VS std::deque
[Benchmarking C++ Containers](https://baptiste-wicht.com/posts/2012/12/cpp-benchmark-vector-list-deque.html)

When this article benchmarked these three different containers these are the main conclusions drawn from the results:
* std::list is very very slow to iterate through the collection due to its very poor spatial locality.
* std::vector and std::deque perform always faster than std::list with very small data
* std::list handles very well large elements
* std::deque performs better than a std::vector for inserting at random positions (especially at the front, which is constant time)
* std::deque and std::vector do not support very well data types with high cost of copy/assignment

Conclusions can be drawn out as to what you should use each data structure for:
* Number crunching: use std::vector or std::deque
* Linear search: use std::vector or std::deque
* Non-trivial data type: use std::list unless you need the container especially for searching. But for multiple modifications of the container, it will be very slow.
* Push to front: use std::deque or std::list

The Pair container, is the simplest container in the STL, as it only can contain two elements. The pairs values can be accessed through its public members; _first_type_ and _second_type_. The pair container is a particular case of tuple.

### Big O Notation Sequence Container Performance

| Container     | Insertion     | Access | Erase        | Find         | 
| ------------- |:-------------:|:-----:|:-------------:|:-------------:|
| Vector / string| Back: O(1) or O(n) Other: O(n) | O(1) |  Back: O(1) Other: O(n) | Sorted: O(log n) Other: O(n) |
| deque         | Back/Front: O(1) Other: O(n)|   O(1)| Back/Front: O(1) Other: O(n)        | Sorted: O(log n)Other: O(n)|
| list          | Back/Front: O(1) With iterator: O(1) Index: O(n)|   Back/Front: O(1) With iterator: O(1) Index: O(n)     | Back/Front: O(1) With iterator: O(1) Index: O(n)| O(n)|

## STL Associative Containers
Associative containers differ from sequence containers in a verity of ways.
For example, they automatically keep themselves sorted. Set and maps reject duplicate entries and maps and multimaps generally ignore half of each object they contain.

| Container     | Insertion     | Access | Erase        | Find          | 
| ------------- |:-------------:|:-----:|:-------------:|:-------------:|
| set / map     | O(log n)    |   --    | O(log n)      | O(log n)      |
| unordered_set / unordered_map  | O(1) or O(n) |   O(1) or O(n)  | O(1) or O(n) | O(1) or O(n)|

The Performance of is data is represented by the [Big O notation](https://en.wikipedia.org/wiki/Big_O_notation) and can be seen in the image below.

![Big O](https://cdn-images-1.medium.com/max/1600/1*yekzNjsqZzGCET2KotEROQ.png "Big O notation")

This big O notation represents the logarithmic growth of the performance of different containers.

# STL Algorithms
The Standard template library contains a large number of algorithms to perform various functions, such as; sort, search, reverse.
These algorithms can be used on almost all of the standard template library containers.
The Full list of algorithms within the template library can be found [here](http://en.cppreference.com/w/cpp/algorithm). 


