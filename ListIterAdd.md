# ListIter::operator+,+=

1. `ListIter<T> operator+(size_t count)`
2. `ListIter<T>& operator+=(size_t count)`
---
1. Repeatedly [[increments|ListIterIncr]] a copy of this ListIter.
2. Repeatedly [[increments|ListIterIncr]] this ListIter.
---
## Function Arguments
|Name|Description|
|---|---|
|count|Number of times to increment|

## Return value
1. Returns incremented copy
2. Reference to this ListIter