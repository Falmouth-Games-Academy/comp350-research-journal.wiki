# STL Algorithms

## Types of containers
| Sequence      | Associative   | Other |
| ------------- |:-------------:| -----:|
| pair          | set           | bitset |
| vector        | multiset      |   valarray |
| list          | map           |     |
| slist         | multimap      |     |
| deque         | hash_set, hash_map, hash_multimap,hash_multiset      |    |





## Sequence Containers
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
* Random Insert/Remove:
* Small data size: use std::vector
* Large element size: use std::list (unless if intended principally for searching)
* Non-trivial data type: use std::list unless you need the container especially for searching. But for multiple modifications of the container, it will be very slow.
* Push to front: use std::deque or std::list

### Big O Notation Sequence Container Performance

| Container     | Insertion     | Access | Erase        | Find         | 
| ------------- |:-------------:|:-----:|:-------------:|:-------------:|
| Vector / string| Back: O(1) or O(n) Other: O(n) | O(1) |  Back: O(1) Other: O(n) | Sorted: O(log n) Other: O(n) |
| deque         | Back/Front: O(1) Other: O(n)|   O(1)| Back/Front: O(1) Other: O(n)        | Sorted: O(log n)Other: O(n)|
| list          | Back/Front: O(1) With iterator: O(1) Index: O(n)|   Back/Front: O(1) With iterator: O(1) Index: O(n)     | Back/Front: O(1) With iterator: O(1) Index: O(n)| O(n)|

## Associative Containers

| Container     | Insertion     | Access | Erase        | Find          | 
| ------------- |:-------------:|:-----:|:-------------:|:-------------:|
| set / map     | O(log n)    |   --    | O(log n)      | O(log n)      |
| unordered_set / unordered_map  | O(1) or O(n) |   O(1) or O(n)  | O(1) or O(n) | O(1) or O(n)|

![Big O](https://cdn-images-1.medium.com/max/1600/1*yekzNjsqZzGCET2KotEROQ.png "Big O notation")