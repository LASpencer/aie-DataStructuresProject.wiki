# Array::insert
1. `void insert(size_t pos, const T& value)`
2. `void insert(size_t pos, const T& value, size_t count)`
3. `void insert(iterator pos, const T& value)`
4. `void insert(iterator pos, const T& value, size_t count)`
5. `template <typename Iter> void insert(iterator pos, Iter first, Iter last)`
---

Inserts copy of _value_ at index _pos_. (2) inserts _count_ copies of _value_. Existing elements (starting with the one at _pos_) will be moved forward in the Array.
If _pos_ is greater than the current size of the Array, this will instead push the inserted element(s) to the end of the Array.

1. Inserts copy of _value_ at index _pos_.
2. Inserts _count_ copies of _value_ at index _pos_.
3. Inserts copy of _value_ before location referenced by _pos_.
4. Inserts _count_ copies of _value_ before location referenced by _pos_.
5. Inserts copies of elements from range [_first_,_last_] before location referenced by _pos_

## Template Parameters
* **T**    Type of Array's elements
* **Iter**    InputIterator dereferencing to T. This is checked with an enable_if template parameter which causes substitution failure if Iter does not have the correct iterator traits.

## Function Arguments
|name|description|
|---|---|
| **pos** | Index at which element(s) will be inserted, or iterator to position before which element(s) will be inserted|
| **value** | Value for inserted element(s) to have|
| **count** | Number of elements to insert|
| **first**,**last** | Iterators defining range from which elements will be copied |

## Iterator Validity
Invalidates iterators following the inserted elements. If the Array had to be resized, all iterators are invalidated, otherwise iterators before _pos_ remain valid

## Exceptions
(3), (4) and (5) throw out of range exceptions if _pos_  is outside the range [begin(), end()+1]
(5) throws invalid argument exception if Iter is a random access iterator and _first_ is after _last_.