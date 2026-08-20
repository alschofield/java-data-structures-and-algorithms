# Dynamic Array
## How It Works
Contiguous generic storage tracks size separately from geometrically grown capacity.
## Required API
`DynamicArray<T>`: constructor; `get(int)`, `set(int,T)`, `insert(int,T)`, `remove(int)`, `size()`, `capacity()`, `isEmpty()`.
## Contract
Indexes are `[0,size)` and insert accepts `size`; get/set/remove reject invalid indexes without mutation; set/remove return replaced/removed values; null elements are valid; storage, not elements, is owned.
## Complexity Targets
Get/set/size/capacity/isEmpty O(1); append amortized O(1); indexed insert/remove O(n); O(n) contiguous space.
