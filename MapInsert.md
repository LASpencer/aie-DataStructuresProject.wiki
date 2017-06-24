#Map::insert
`bool insert(const K& key, V value = V())`

Inserts key-value pair into map. If the map is empty, this becomes the root. Otherwise, the key is searched for in the map until either a node containing it is found (resulting in a failure to insert the node), or a nullptr is reached. The pair is placed in a new node in that position in the tree. Then, the tree is rebalanced.

## Template Parameters
* **K** Type of key used in map
* **V** Type of value contained in map

## Function Arguments
|**Name**|**Description**|
|**key**|New key to insert into map|
|**value**|Value associated with new key|

## Return Value
Returns true if key-value pair could be inserted into map. Returns false if the key matches one already in the map.

## Iterator Validity
Already existing iterators remain valid