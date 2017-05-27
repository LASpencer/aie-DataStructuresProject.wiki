# Deque::Peek
`const T& peek(size_t pos) const`

Gets value of an element in the deque

## Template Parameters
* **T** Type of element contained in deque

## Function Arguments
|Name|Description|
|---|---|
|pos|Position of element in deque, with the back being 0|

## Return value
Constant reference to element at _pos_. If _pos_ is greater than size, will instead return front of the deque.

## Exceptions
Throws Out of Range exception if deque is empty