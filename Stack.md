# Stack
`template<typename T> class Stack`

A template class for creating stacks. This is implemented using a [[dynamic array|Array]], as it is inexpensive to add or remove the last element of a dynamic array (unless it has to be resized). 

## Template Parameters
* **T**    Type of the elements

## Member Variables
|Name|Access|Type|Description|
|---|---|---|---|
| **m_array** | private | Array<T> | Array containing elements|

## Member Functions
|Name|Description|
|---|---|
|[[(constructor)|StackCtor]]| Create a Stack |
|empty|Checks if the Stack has no elements|
|size|Returns number of elements in Stack|
|push|Adds an element to the top of the Stack|
|[[pop|StackPop]]|Removes element from the top of the Stack|
|[[top|StackTop]]|Returns top element of Stack|
|[[peek|StackPeek]]|Returns value of element in Stack|