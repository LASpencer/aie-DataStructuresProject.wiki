# Array::erase
`iterator erase(size_t pos)`

Erases element at index _pos_ and returns iterator to next element.

## Function Arguments
* **pos** Index of element to erase

## Return Value
Iterator pointing to element following the erased element. If it was the last element, the iterator is end().

## Iterator Validity
Invalidates iterators following the erased elements. Iterators to elements before _pos_ remain valid.

## Exceptions
Throws out of range exception if pos >= size of array