# List::Erase
1. `iterator erase(iterator position)`
2. `iterator erase(iterator first, iterator last)`

---

1. Removes element at _position_
2. Removes all elements in range from _first_ to _last_

## Function Arguments
|Name|Description|
|---|---|
|**position**|Position of element to erase from list|
|**first**,**last**|Iterators defining range to erase, including _first_ but not _last_|

## Return Value
Returns iterator following erased element(s). If last element erased, this will be the end iterator

## Iterator Validity
Invalidates iterators pointing to erased elements

## Exceptions
Throws Invalid Argument if _position_, _first_ or _last_ is not an iterator over this list
Throws Out of Range if _position_ or _first_ is end iterator, or if _last_ cannot be reached by incrementing _first_ 