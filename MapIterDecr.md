# MapIter::operator--
1. `MapIter<K, V>& operator--()`
2. `MapIter<K, V> operator--(int)`
---
Sets m_node of MapIter to predecessor of current node (with next lowest key in map). If m_node has lowest key, no change. If this is the end iterator (m_node is nullptr), m_node is set to the node with the greatest key in the map.

## Return Value
1. Pre-increment return MapIter after being incremented
2. Post-increment returns copy of this MapIter before it was incremented