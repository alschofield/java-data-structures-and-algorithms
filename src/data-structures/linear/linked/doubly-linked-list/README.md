# Doubly Linked List
## How It Works
Each node has previous and next links; retained head and tail make both ends constant time.
## Required API
`DoublyLinkedList<T>`: constructor; `pushFront(T)`, `pushBack(T)`, `popFront()`, `popBack()`, `get(int)`, `insert(int,T)`, `remove(int)`, `size()`, `isEmpty()`.
## Contract
Maintain reciprocal links and synchronized head/tail; indexes are `[0,size)` and insert accepts size; indexed walks start at the nearer end; failures preserve state and the final removal clears both ends.
## Complexity Targets
End operations/size/isEmpty O(1); indexed operations O(n), at most n/2 steps; O(n) node space.
