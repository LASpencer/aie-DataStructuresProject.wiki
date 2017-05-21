# ListIter
`template <typename T> class ListIter : public std::iterator<std::bidirectional_iterator_tag, T>`

Bidirectional iterator for double linked list.

## Template Parameters
* **T**   Type of elements in list

## Member Types
|Type name|Definition|
|---|---|
|iterator_category|std::bidirectional_iterator_tag|
|difference_type|std::ptrdiff_t|
|value_type|T|
|pointer|T*|
|reference|T&|

## Member Variables
|Name|Access|Type|Description|
|---|---|---|---|
|m_node|private|ListNode<T>*|List node containing referenced element|
|m_list|private|List<T>*|List containing referenced element|

## Member Functions
|Name|Description|
|---|---|
|(constructor)||
|(destructor)||
|operator=||
|operator==, operator !=||
|operator*|Returns reference to element|
|operator->|Access member of element|
|[[operator++|ListIterIncr]]|Increment iterator|
|[[operator--|ListIterDecr]]|Decrement iterator|

