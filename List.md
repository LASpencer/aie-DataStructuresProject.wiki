# List
`template <typename T> class List`

A templated class for double linked lists

## Template Parameters
* **T**    Type of the elements

## Member Types
|Type name|Definition|
|---|---|
|iterator|[[ListIter<T>|ListIter]]
|difference_type|std::ptrdiff_t|
|size_type|size_t|
|value_type|T|
|pointer|T*|
|reference|T&|

## Member Variables
|Name|Access|Type|Description|
|---|---|---|---|
|m_front|private|[[ListNode<T>|ListNode]]|First element of list|
|m_back|private|[[ListNode<T>|ListNode]]|Last element of list|

## Member Functions
|Name|Description|
|---|---|
|[[(constructor)|ListCtor]]|Create a List|
|(destructor)|Destroy List|
|begin| Return [[iterator|ListIter]] to beginning|
|end|Return[[iterator|ListIter]] to end|
|[[front|ListFrontBack]]|Returns reference to first element|
|[[back|ListFrontBack]]|Returns reference to last element|
|[[push_front|ListPush]]|Push element to front of list|
|[[push_back|ListPush]]|Push element to back of list|
|[[pop_front|ListPop]]|Remove element from front of list|
|[[pop_back|ListPop]]|Remove element from back of list|
|[[insert|ListInsert]]|Insert elements into list|
|[[erase|ListErase]]|Erase elements|
|[[remove|ListRemove]]|Remove element with specific value]]
|size|Returns number of elements in list|
|empty|Tests whether list has any elements|
|clear|Remove all elements from list|

## See Also
[[ListNode]]