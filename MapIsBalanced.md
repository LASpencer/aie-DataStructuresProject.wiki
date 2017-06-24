# Map::isBalanced
`bool isBalanced() const`

Tests if map's tree follows red-black tree rules. These are:
* The root is marked as black
* The path from the root to any leaf passes through the same number of black nodes as the path to any other leaf
* No red node has a red parent or child

If the tree is a valid red-black tree, it will be mostly balanced.

## Return Value
True if the map's tree is a valid red-black tree.