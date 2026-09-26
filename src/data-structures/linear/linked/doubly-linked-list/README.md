# Doubly Linked List

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Each node has previous and next links; retained head and tail make both ends constant time.

## Required API

`DoublyLinkedList<T>`: constructor; `pushFront(T)`, `pushBack(T)`, `popFront()`, `popBack()`, `get(int)`, `insert(int,T)`, `remove(int)`, `size()`, `isEmpty()`.

## Contract

The list stores and returns the same object references, including `null`. Maintain reciprocal links and synchronized head and tail. `get` and `remove` accept indexes in `[0, size)`; `insert` also accepts `size`; an invalid index throws `IndexOutOfBoundsException` before mutation. Empty `popFront` and `popBack` throw `NoSuchElementException` without mutation. Indexed walks start at the nearer end, and final removal clears both ends.

## Complexity Targets

End operations/size/isEmpty O(1); indexed operations O(n), at most n/2 steps; O(n) node space.

## Verification

Verify reciprocal links through insertions and removals at both ends, nearer-end indexed access, invalid-index exceptions, and final-node removal.
