# Array::insert
1. `void insert(size_t pos, const T& value)`
2. `void insert(size_t pos, const T& value, size_t count)`

---

Inserts copy of _value_ at index _pos_. (2) inserts _count_ copies of _value_. Existing elements (starting with the one at _pos_) will be moved forward in the Array.
If _pos_ is greater than the current size of the Array, this will instead push the inserted element(s) to the end of the Array.

## Template Parameters
* **T**    Type of Array's elements

## Function Arguments
* **pos**    Index at which element(s) will be inserted
* **value**    Value for inserted element(s) to have
* **count**    Number of elements to insert