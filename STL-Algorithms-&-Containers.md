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

## Associative Containers
