#List::Constructor
1. `List()`
2. `List(std::initializer_list<T> iList)`
3. `template <typename Iter> List(Iter first, Iter last)`
4. `List(const List<T>& other)`
5. `List(List<T>&& other)`

***

1. Default constructor
2. Constructs from elements in initializer list
3. Constructs list from elements in range from _first_ to _last_
4. Copy constructor
5. Move constructor

## Template Parameters
* **T**    Type of List's elements
* **Iter**    Iterator with value type T