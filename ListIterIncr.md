# ListIter::operator++
1. `ListIter<T>& operator++()`
2. `ListIter<T> operator++(int)`

---

Sets m_node of ListIter to next node in list. If this is end iterator (m_node is nullptr), no change.

## Return Value
1. Pre-increment returns ListIter after being incremented
2. Post-increment returns copy of this ListIter before it was incremented