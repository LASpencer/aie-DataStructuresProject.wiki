# Stack::Peek
`const T& peek(size_t pos = 0) const`

Gets value of an element in the stack

## Template Parameters
* **T** Type of element contained in stack

## Function Arguments
|Name|Description|
|---|---|
|pos|Position of element in stack, with the top being 0|

## Return value
Constant reference to element at _pos_. If _pos_ is greater than size, will instead return bottom of stack.

## Exceptions
Throws Out of Range exception if stack is empty