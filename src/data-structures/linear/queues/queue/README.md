# Queue
## How It Works
An array-backed circular buffer keeps independent wrapped head and tail indexes.
## Required API
`Queue<T>`: constructor; `enqueue(T)`, `dequeue()`, `peek()`, `size()`, `isEmpty()`.
## Contract
Null values are valid; enqueue adds at the back; dequeue removes and peek preserves the oldest item; empty access signals failure without mutation; no dequeue shifts elements.
## Complexity Targets
Enqueue amortized O(1); dequeue/peek/size/isEmpty O(1); O(n) contiguous space.
