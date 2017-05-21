# Array::erase
1. `iterator erase(size_t pos)`
2. `iterator erase(iterator pos)`

***

Erases element at index _pos_ and returns iterator to next element.

## Function Arguments
* **pos** Index of element to erase in (1), iterator referencing element to erase in (2)

## Return Value
Iterator pointing to element following the erased element. If it was the last element, the iterator is end().

## Iterator Validity
Invalidates iterators following the erased elements. Iterators to elements before _pos_ remain valid.

## Exceptions
1. Throws out of range exception if pos >= size of array
2. Throws out of range exception if pos is outside the range [begin(),end()]