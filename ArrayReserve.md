# Array::reserve
`void reserve(size_t capacity)`

If _capacity_ is greater than current capacity, reallocate memory so there is enough space. This increases the Array's capacity by a power of two, to minimize the number of reallocations that need to be made. A new array is created on the heap with the increased capacity, the Array's elements are copied to it, and the old array's memory is freed.


## Function Arguments
* **capacity**    number of elements m_array must have memory for