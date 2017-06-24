# ListIter
`template <typename T> class ListIter : public std::iterator<std::bidirectional_iterator_tag, T>`

Bidirectional iterator for double linked list.

## Template Parameters
* **T**   Type of elements in list

## Member Types
|Type name|Definition|
|---|---|
|iterator_category|std::bidirectional_iterator_tag|
|value_type|T|

## Member Variables
|Name|Access|Type|Description|
|---|---|---|---|
|m_node|private|ListNode<T>*|Pointer to list node containing referenced element|
|m_list|private|List<T>*|Pointer to list containing m_node|

## Member Functions
|Name|Description|
|---|---|
|(constructor)||
|(destructor)||
|operator=|Assignment operator|
|operator==, operator !=|ListIters are equal if m_list and m_node are equal|
|operator*|Returns reference to element|
|operator->|Access member of element|
|[[operator++|ListIterIncr]]|Increment iterator|
|[[operator--|ListIterDecr]]|Decrement iterator|
|[[operator+,+=|ListIterAdd]]|Addition operator|
|[[operator-,-=|ListIterSub]]|Subtraction operator|

