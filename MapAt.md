# Map::at
1. `V& at(const K& key)`
2. `const V& at(const K& key) const`
---
Returns reference to value associated with _key_. Unlike [[MapSubscript|operator[]]] if the key is not found, an exception is thrown rather than inserting a new pair.

## Template Parameters
* **K** Type of key used in map
* **V** Type of value contained in map

## Function Arguments
**key** Key associated with value required

## Return Value
1. Reference to value associated with _key_
2. Const reference to value associated with _key_

## Exceptions
Throws Out of Range exception if _key_ does not exist in map