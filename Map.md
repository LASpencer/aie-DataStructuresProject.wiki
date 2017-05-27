`template<typename K, typename V> class Map`

A templated class for maps. The map is implemented with a self balancing tree. The tree is made up of TreeNode objects containing the key and value for each element, and pointers to its parent and child TreeNodes.

## Template Parameters
* **K** Type of key used in map
* **V** Type of value contained in map

## Member Types
|Type Name|Definition|
|---|---|
|Node|TreeNode<K,V>|

## Member Variables
|Name|Access|Type|Description|
|m_root|private|TreeNode<K,V>|Root node of tree containing elements|

## Member Functions