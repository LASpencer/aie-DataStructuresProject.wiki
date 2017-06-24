# Map::erase
1. `bool erase(const K& key)`
2. `iterator erase(iterator pos)`
3. `iterator erase(iterator first, iterator last)`

---
1. Erases key-value pair with key _key_
2. Erases key-value pair referenced by iterator _pos_ and returns iterator to succeeding key-value pair
3. Erases key-value pairs in range [_first_,_last_] and returns iterator to succeeding key-value pair

After each element is erased, the map's tree is rebalanced.

## Template Parameters
* **K** Type of key used in map

## Function Arguments
* **key** Key of key-value pair to erase
* **pos** Iterator referencing key-value pair to erase
* **first**,**last** Iterators defining range of key-value pairs to erase

---
## Return Value
1. True if key-value pair erased, false if _key_ could not be found
2. Iterator to key-value pair succeeding erased key-value pair. 
3. Iterator to key-value pair succeeding erased key-value pairs. 

## Iterator Validity
Invalidates iterators to any erased elements. Other iterators remain valid.

## Exceptions
* (2) and (3) throw invalid argument exceptions if _pos_, _first_, or _last_ are not iterators of this map.
* (3) throws invalid argument exception if _last_ cannot be reached by incrementing _first_
* (2) throws out of range exception if _pos_ is end iterator. 