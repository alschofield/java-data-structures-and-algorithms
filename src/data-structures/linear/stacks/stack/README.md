# Stack
## How It Works
An array-backed LIFO keeps its top at the final used index and grows geometrically.
## Required API
`Stack<T>`: constructor; `push(T)`, `pop()`, `peek()`, `size()`, `isEmpty()`.
## Contract
Null values are valid; pop removes and peek preserves the latest pushed value; empty pop/peek signal failure without mutation; the structure owns only its backing storage.
## Complexity Targets
Push amortized O(1); pop/peek/size/isEmpty O(1); O(n) contiguous space.
