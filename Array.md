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

## Constants
|Name|Type|Description|
|---|---|---|
|**DEF_CAPACITY**| size_t| Minimum capacity of new array|

## Member Functions
|Name|Description|
|---|---|
|[[(constructor)|ArrayCtor]]| Create an Array |
|(destructor)|Destroy array|
|[[operator=|ArrayCopyAssignment]]|Copy assignment operator|
|[[operator[]|ArraySubscript]]|Get reference to element |
|operator==,!=| Tests if Arrays have same elements|
|size|Returns number of elements in array|
|capacity|Returns number of elements memory is allocated for|
|empty|Tests whether array has no elements|
|[[reserve|ArrayReserve]]|Allocates more memory|
|[[shrink_to_fit|ArrayShrink]]|Free unused memory|
|clear|Remove all elements from array|
|[[insert|ArrayInsert]]|Insert element before given index|
|[[erase|ArrayErase]]|Remove element at given index|
|push_back|Insert element at end of array|
|[[pop_back|ArrayPop]]|Removes element from end of array and returns it|