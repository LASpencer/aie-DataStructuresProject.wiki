#List::insert
1. void insert(iterator position, const T& value)
2. void insert(iterator position, size_t count, const T& value)
3. template <typename Iter> void insert(iterator position, Iter first, Iter last)

---
1. Inserts value before _position_
2. Inserts _count_ copies of _value_ before _position_
3. Inserts all elements in range _first_ to _last_ before _position_

## Template Parameters
* **T**    Type of List's elements
* **Iter**    Iterator with value type T

## Function Arguments
|Name|Description|
|---|---|
|**position**|Position to insert values before|
|**value**|Value to insert into list|
|**count**|Number of copies to insert|
|**first**,**last**|Iterators defining elements to insert into list, including _first_ but not _last_|

## Exceptions
Throws Invalid Argument exception if _position_ is not an iterator of this list	