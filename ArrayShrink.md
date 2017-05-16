# Array::shrink_to_fit
`void shrink_to_fit(size_t capacity = 0)`

Attempts to reallocate memory to free up resources. The next power of two after _capacity_ or m_size (whichever is greater) is compared to the current m_capacity. If it is greater, a new array of that size is allocated on the heap with elements copied from the old array, and that array is destroyed.

## Function Arguments
* **capacity**    minimum capacity required for array