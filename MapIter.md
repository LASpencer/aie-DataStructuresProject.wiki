# MapIter

`template <typename K, typename V> class MapIter : public std::iterator<std::bidirectional_iterator_tag, std::pair<const K&,V&>>`

Bidirectional iterator for map

## Template Parameters
* **K** Type of key used in map
* **V** Type of value contained in map

## Member Types
|**Type name**|**Definition**|
|---|---|
|iterator_category|std::bidirectional_iterator_tag|
|value_type|std::pair<const K&,V&>|

## Member Variables
|**Name**|**Access**|**Type**|**Description**|
|---|---|---|---|
|m_map|private|Map<K,V>*|Pointer to map being iterated over|
|m_node|private|TreeNode<K,V>*|Pointer to tree node referenced, or nullptr if end iterator|

## Member Functions
|**Name**|**Description**|
|---|---|
|(constructor)||
|(destructor)||
|operator)|Returns pair containing references to key and value in m_node |
|operator->|Access member of pair containing references to key and value in m_node|
|operator==, operator!=|MapIters are equal if both iterators belong to same map and refer to same node|
|[[operator++|MapIterIncr]]|Increment iterator|
|[[operator--|MapIterDecr]]|Decrement iterator|
|[[operator+,+=|MapIterAdd]]|Addition iterator|
|[[operator-,-=|MapIterSub]]|Subtraction iterator|