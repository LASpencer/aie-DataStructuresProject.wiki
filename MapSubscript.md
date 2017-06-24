# Map::operator[]
1. `V& operator[](const K& key)`
2. `const V& operator[](const K& key) const`

Returns reference to value associated with _key_. If _key_ does not exist in the map, it will be inserted.

## Template Parameters
* **K** Type of key used in map
* **V** Type of value contained in map

## Function Arguments
**key** Key associated with value required

## Return Value
---
1. Reference to value associated with _key_
2. Const reference to value associated with _key_