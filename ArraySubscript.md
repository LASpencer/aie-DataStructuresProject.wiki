# Array::operator[]
1. `T& operator[](size_t pos)`
2. `const T& operator[](size_t pos) const`
***
Returns a reference to the element at index _pos_. If _pos_ is greater than the current size of the array, this will throw an out of range exception.

## Template Parameters
* **T**    Type of array's elements

## Function Arguments
* **pos**    Index of element being referred to

## Return Value
1. Reference to element
2. Constant reference to element

## Exceptions
Throws out of range exception if _pos_ is greater than the array's size