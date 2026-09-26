# Binary Heap

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

A contiguous complete tree uses indices and sift-up/sift-down to keep its comparator extreme at the root.

## Required API

`BinaryHeap<T>`: constructor accepting `Comparator<T>`; `push(T)`, `pop()`, `peek()`, `size()`, `isEmpty()`.

## Contract

The comparator defines the root extreme. `push` stores the supplied reference; `pop` returns and removes the root; `peek` returns it without mutation. `pop` and `peek` on an empty heap throw `NoSuchElementException` without mutation. Use children `2i+1` and `2i+2` only where the arithmetic remains in range; equal priorities have no stable order. Geometric capacity growth must fail before publishing a partial push.

## Complexity Targets

Push/pop O(log n), peek/metadata O(1), bottom-up build O(n), O(n) contiguous space.

## Verification

Verify heap ordering, empty-operation exceptions, equal-priority behavior, and growth; use a bottom-up build only if a build API is later documented.
