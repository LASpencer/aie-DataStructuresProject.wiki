# Array::erase
1. `iterator erase(size_t pos)`
2. `iterator erase(iterator pos)`
3. `iterator erase(iterator first, iterator last)`

***

1. Erases element at index _pos_ and returns iterator to next element.
2. Erases element referenced by iterator _pos_ and returns iterator to next element.
3. Erases elements in range [_first_,_last_] and returns iterator to next element.

## Function Arguments
* **pos** Index of element to erase in (1), iterator referencing element to erase in (2)
* **first**,**last** Iterators defining range of elements to delete

## Return Value
Iterator pointing to element following the erased element. If it was the last element, the iterator is end().

## Iterator Validity
Invalidates iterators following the erased elements. Iterators to elements before _pos_ (or _first_) remain valid.

## Exceptions
1. Throws out of range exception if pos >= size of array
2. Throws out of range exception if pos is outside the range [begin(),end()]
3. Throws out of range exception if _first_ is outside the range [begin(),end() or _last_ is outside the range [_first_,end()+1]