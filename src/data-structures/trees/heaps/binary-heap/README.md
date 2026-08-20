# Binary Heap
## How It Works
A contiguous complete tree uses indices and sift-up/sift-down to keep its comparator extreme at the root.
## Required API
`BinaryHeap<T>`: constructor accepting `Comparator<T>`; `push(T)`, `pop()`, `peek()`, `size()`, `isEmpty()`.
## Contract
Use children `2i+1`, `2i+2` and no node allocation; pop/peek fail cleanly on empty; equal priorities have no stable order; geometric growth failure preserves state.
## Complexity Targets
Push/pop O(log n), peek/metadata O(1), bottom-up build O(n), O(n) contiguous space.
