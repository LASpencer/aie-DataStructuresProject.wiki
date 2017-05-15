# Array
`template <typename T> class Array`

A templated class for dynamically allocated arrays

## Template Parameters
* **T**    Type of the elements

## Member Variables
|Name|Access|Type|Description|
|---|---|---|---|
| **m_array** | private | T* | Pointer to array on heap|
| **m_size** | private | size_t| Number of elements stored in array|
|**m_capacity**|private| size_t| Number of elements allocated for on heap|

## Member Functions
|Name|Description|
|---|---|
|operator[]|Get reference to element |
|size|Returns number of elements in array|
|capacity|Returns number of elements memory is allocated for|
|empty|Tests whether array has no elements|
|reserve|Allocates more memory|
|shrink_to_fit|Free unused memory|
|clear|Remove all elements from array|
|insert|Insert element before given index|
|erase|Remove element at given index|
|push_back|Insert element at end of array|
|pop_back|Remove element from end of array|