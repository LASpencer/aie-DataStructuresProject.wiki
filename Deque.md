# Deque
`template<typename T> class Deque : public Queue<T>`

Templated class for double ended queues. This is implemented using a [[List]] as elements can be easily removed from both the front and back of a list.

## Template Parameters

* **T** Type of the elements

## Member Variables

|Name|Access|Type|Description|
|---|---|---|---|
|m_list|private|[[List<T>|List]]|List containing elements|

## Member Functions
|Name|Description|
|---|---|
|[[(constructor)|DequeCtor]]||
|[[front|QueueFront]]|Returns reference to front element of deque|
|[[back|DequeBack]]|Returns reference to back element of deque|
|empty|Returns true if deque has no elements|
|size|Returns number of elements in deque|
|push_front|Adds element to front of deque|
|push, push_back|Adds element to back of deque|
|[[pop, pop_front|QueuePop]]|Removes front element of deque|
|[[pop_back|DequePop]]|Removes back element of deque|
|[[peek|DequePeek]]|Returns value of element in deque|