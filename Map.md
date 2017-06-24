`template<typename K, typename V> class Map`

A templated class for maps. The map is implemented with a self balancing Red-Black tree. The tree is made up of TreeNode objects containing the key and value for each element, and pointers to its parent and child TreeNodes.

## Template Parameters
* **K** Type of key used in map
* **V** Type of value contained in map

## Member Types
|Type Name|Definition|
|---|---|
|iterator|[[MapIter]]|
|Node|TreeNode<K,V>|

## Member Variables
|Name|Access|Type|Description|
|---|---|---|---|
|m_root|private|TreeNode<K,V>|Root node of tree containing elements|

## Member Functions
|Name|Description|
|---|---|
|[[(constructor)|MapCtor]]|Create a map|
|(destructor)|Destroy the map|
|[[insert|MapInsert]]|Insert new element into map|
|[[erase|MapErase]]|Erase element from map|
|[[operator[]|MapSubscript]]|Get reference to value associated with key|
|[[at|MapAt]]|Get reference to value associate with key|
|begin|Gets iterator to element with lowest key|
|end|Gets end iterator|
|exists|Returns true if key exists in map|
|[[isBalanced|MapIsBalanced]]|Returns true if tree is mostly balanced|
|flattenMap|Returns an array containing all key-value pairs in map|
|size|Returns number of key-value pairs in map|
|empty| Returns true if map has no elements|

---
## See Also
[[TreepNode]]