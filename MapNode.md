# MapNode
`template<typename K, typename V> class TreeNode`

## Template Parameters
* **K** Type of key used in node
* **V** Type of value contained in node

## Member Variables
|**Name**|**Access**|**Type**|**Description**|
|---|---|---|---|
|m_key|private|K|Key contained in node|
|m_value|private|V|Value contained in node|
|m_red|private|bool|Flag indicating whether the node is considered red or black|
|m_parent|private|TreeNode<K,V>*|Parent of this node|
|m_left|private|TreeNode<K,V>*|Child of this node with lower key value|
|m_right|private|TreeNode<K,V>*|Child of this node with greater key value|

## Member Functions
|**Name**|**Description**|
|---|---|
|[[(constructor)|MapNodeCtor]]|Create a map node|
|(destructor)|Destroys the map node and all descendants|
|destroySubtree|Destroys all descendants of this node|
|copySubtree|Copies other node and its descendants|
|getSibling|Returns the other child of this node's parent|
|getPredecessor|Returns node in tree with next lowest key|
|getSuccessor|Returns node in tree with next greatest key|
|getSubtreeMin|Returns node with lowest key among this and its descendants|
|getSubtreeMax|Returns node with greatest key among this and its descendants|