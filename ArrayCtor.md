# Array::Constructor
1. `Array()`
2. `Array(size_t count, T value = T())`
3. `Array(std::initializer_list<T> list)`
4. `Array(const Array<T>& other)`

---
1. Default constructor
2. Constructs an array of _count_ elements, each a copy of _value_
3. Constructs an array containing elements copied from _list_
4. Copy constructor

## Template Parameters
* **T**   Type of elements in array

## Function Arguments
* **count**    Number of elements to include in array
* **value**    Value to initialize array's elements
* **list**    An initializer list containing the array's elements
* **other**    Array to copy