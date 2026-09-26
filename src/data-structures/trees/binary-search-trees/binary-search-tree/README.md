# Binary Search Tree

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

An unbalanced ordered binary tree places smaller values left and larger values right.

## Required API

`BinarySearchTree<T>`: constructor accepting `Comparator<T>`; `insert(T)`, `find(T)`, `contains(T)`, `remove(T)`, `inOrder(Consumer<T>)`, `size()`, `isEmpty()`.

## Contract

The comparator defines ordering and equality. Values are non-null; a null value throws `NullPointerException` before mutation. Duplicate insertion is rejected while retaining the first stored reference. `remove` handles leaf, one-child, two-child, and root cases; removing an absent value leaves the tree unchanged. `find` returns the stored reference for an equal query. `inOrder` invokes the supplied `Consumer<T>` once per stored value in strictly increasing comparator order; because its API returns `void`, it has no early-stop result.

## Complexity Targets

Balanced lookup/insert/remove O(log n), unbalanced worst O(n); traversal O(n); O(n) nodes plus O(height) work space.

## Verification

Verify comparator-defined duplicates, reference preservation, every removal topology including root removal, sorted in-order delivery, and degenerate-tree complexity.
