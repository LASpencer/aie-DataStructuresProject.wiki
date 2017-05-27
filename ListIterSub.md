# ListIter::operator-,-=

1. `ListIter<T> operator-(size_t count)`
2. `ListIter<T>& operator-=(size_t count)`
---
1. Repeatedly [[decrements|ListIterDecr]] a copy of this ListIter.
2. Repeatedly [[decrements|ListIterDecr]] this ListIter.
---
## Function Arguments
|Name|Description|
|---|---|
|count|Number of times to decrement|

## Return value
1. Returns decremented copy
2. Reference to this ListIter