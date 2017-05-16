# Array::operator=
`Array<T>& operator=(const Array<T>& other)`

Copies elements from other Array. This will delete and reassign the memory used by this Array.

## Template Parameters
* **T**    Type of array's elements

## Function Arguments

* **other**    Const reference to Array<T> to be copied

## Return Value
Reference to this