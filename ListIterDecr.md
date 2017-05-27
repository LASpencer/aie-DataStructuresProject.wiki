# ListIter::operator--
1. `ListIter<T>& operator--()`
2. `ListIter<T> operator--(int)`

---

Sets m_node of ListIter to previous node in list. If m_node is the first node, no change. If this is the end iterator (m_node is nullptr), m_node is set to the last node in the list.

## Return Value
1. Pre-decrement returns ListIter after being decremented
2. Post-decrement returns copy of this ListIter before it was decremented