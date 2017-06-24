# ListNode
`template <typename T> class ListNode`

A node containing an element in a [[List]].

## Template Parameters
* **T**    Type of element stored in node

## Member Variables
|Name|Access|Type|Description|
|---|---|---|---|
| **value** | public | T | Value stored in node|
| **m_previous** | private | ListNode<T>*| Pointer to previous node, or null if this is first|
| **m_next** | private | ListNode<T>*| Pointer to next node, or null if this is last|

## Member Functions
|Name|Description|
|---|---|