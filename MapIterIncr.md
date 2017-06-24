# MapIter::operator++
1. `MapIter<K, V>& operator++()`
2. `MapIter<K, V> operator++(int)`
---
Sets m_node of MapIter to successor of current node (with next greatest key value in map). If m_node is nullptr, no change.

## Return Value
1. Pre-increment return MapIter after being incremented
2. Post-increment returns copy of this MapIter before it was incremented