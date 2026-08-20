# Singly Linked List
## How It Works
Nodes have one forward link and the list keeps only its head.
## Required API
`SinglyLinkedList<T>`: constructor; `pushFront(T)`, `pushBack(T)`, `popFront()`, `popBack()`, `get(int)`, `insert(int,T)`, `remove(int)`, `size()`, `isEmpty()`.
## Contract
Null values are valid; indexes are `[0,size)` and insert accepts `size`; failed access/mutation preserves state; removing the final node restores a valid empty list.
## Complexity Targets
Front push/pop, size, isEmpty O(1); all other listed mutations/access O(n); O(n) node space.
