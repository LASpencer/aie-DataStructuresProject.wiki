# Queue
`template<typename T> class Queue`

Templated class for queues. This is implemented using a [[List]] as elements can be easily removed from both the front and back of a list.

## Template Parameters

* **T** Type of the elements

## Member Variables

|Name|Access|Type|Description|
|---|---|---|---|
|m_list|private|[[List<T>|List]]|Lest containing elements|

## Member Functions
|Name|Description|
|---|---|
|[[(constructor)|QueueCtor]]||
|[[front|QueueFront]]|Returns reference to front element of queue|
|[[back|QueueBack]]|Returns reference to back element of queue|
|empty|Returns true if queue has no elements|
|size|Returns number of elements in queue|
|push|Adds element to back of queue|
|[[pop|QueuePop]]|Removes front element of queue|