# Array::Constructor
1. `Array()`
2. `Array(size_t count, T value = T())`
3. `Array(std::initializer_list<T> list)`
4. `template<typename Iter> Array(Iter first, Iter last)`
5. `Array(const Array<T>& other)`

---
1. Default constructor
2. Constructs an array of _count_ elements, each a copy of _value_
3. Constructs an array containing elements copied from _list_
4. Constructs an array from elements in range _first_ to _last_.
5. Copy constructor
---
## Template Parameters
* **T**   Type of elements in array
* **Iter**    InputIterator dereferencing to T. This is checked with an enable_if template parameter which causes substitution failure if Iter does not have the correct iterator traits (`typename = typename std::enable_if<std::is_same<std::iterator_traits<Iter>::value_type, T>::value, Iter>`)

## Function Arguments
|Name|Description|
|---|---|
| **count** | Number of elements to include in array|
| **value** | Value to initialize array's elements|
| **list** | An initializer list containing the array's elements|
| **first**, **last**| Iterators defining the range of elements to copy into Array. This range includes _first_, but not _last_|
| **other** | Array to copy|

## Exceptions
(4) throws Invalid Argument exception if Iter is a random access iterator and _last_ cannot be reached by incrementing _first_.