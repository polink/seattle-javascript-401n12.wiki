![cf](http://i.imgur.com/7v5ASc8.png) 35: Hash Tables
===

## Resources
* Watch [what is a hash table?](https://www.youtube.com/watch?v=MfhjkfocRR0)
![Hash Table Chaining](https://i.imgur.com/vlgQzmN.png)<br>
This video explains that a hash table is an array-like object. If multiple items need to be pushed into the same index, a process called 'chaining' occurs and makes a linked list out of that index.

* Read [basics of hash tables](https://www.hackerearth.com/practice/data-structures/hash-tables/basics-of-hash-tables/tutorial/)
Hash function requirements:
1. Easy to compute
1. Uniform Distribution
1. Less collisions

Hash table: a data structure that is used to store key/value pairs. Uses hash function to compute index into array. Avg time to search through should be O(1).

Here they define chaining as "separate chaining" or "open hashing"

Linear probing (open addressing or closed hashing)
All entry records stored in array itself. Applies hashed value to unoccupied index, otherwise if full, finds another unoccupied spot.

Open addressing refers to how the location/address of item is not determined by hash value.

They also talk about quadratic probing, double hashing. All seem to have different intervals between probes.

* Skim [hash table wiki](https://en.wikipedia.org/wiki/Hash_table)