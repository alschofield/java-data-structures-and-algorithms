# Binary Search Tree
## How It Works
An unbalanced ordered binary tree places smaller values left and larger values right.
## Required API
`BinarySearchTree<T>`: constructor accepting `Comparator<T>`; `insert(T)`, `find(T)`, `contains(T)`, `remove(T)`, `inOrder(Consumer<T>)`, `size()`, `isEmpty()`.
## Contract
Values are non-null; duplicates are rejected while retaining the first object; remove handles leaf, one-child, two-child, and root cases; in-order emits strictly increasing values and supports early stop through an idiomatic visitor result.
## Complexity Targets
Balanced lookup/insert/remove O(log n), unbalanced worst O(n); traversal O(n); O(n) nodes plus O(height) work space.
