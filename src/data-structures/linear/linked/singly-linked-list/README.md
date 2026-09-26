# Singly Linked List

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Nodes have one forward link and the list keeps only its head.

## Required API

`SinglyLinkedList<T>`: constructor; `pushFront(T)`, `pushBack(T)`, `popFront()`, `popBack()`, `get(int)`, `insert(int,T)`, `remove(int)`, `size()`, `isEmpty()`.

## Contract

The list stores and returns the same object references, including `null`. `get` and `remove` accept indexes in `[0, size)`; `insert` also accepts `size`; an invalid index throws `IndexOutOfBoundsException` before mutation. `popFront` and `popBack` on an empty list throw `NoSuchElementException` without mutation. Removing the final node restores a valid empty list.

## Complexity Targets

Front push/pop, size, isEmpty O(1); all other listed mutations/access O(n); O(n) node space.

## Verification

Verify empty and one-node end cases, valid boundary indexes, invalid-index exceptions with unchanged state, and final-node removal.
