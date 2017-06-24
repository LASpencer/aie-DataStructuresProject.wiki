# Map::Constructor
1. `Map()`
2. `Map(std::initializer_list<std::pair<K, V>> list)`
3. `Map(const Map<K, V>& other)`
4. `Map(Map<K, V>&& other)`

---
1. Default Constructor
2. Constructs a map containing key-value pairs copies from _list_
3. Copy Constructor
4. Move Constructor

---
## Template Parameters
* **K** Type of key used in map
* **V** Type of value contained in map

## Function Arguments
|Name|Description|
|---|---|
|**list**|An initializer list containing key-value pairs. If a key appears in more than one pair, only the first pair with that key will be included in the map|
|**other**|Map to copy or move|

## Exceptions