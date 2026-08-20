# Linear Search
## How It Works
Sequentially compare each item until the first match or exhaustion.
## Required API
`LinearSearch.indexOf(T[] items, T key, Comparator<T>)` returning `OptionalInt`.
## Contract
Works on unsorted input; reports the first duplicate; empty or null input is not found; never mutates input.
## Complexity Targets
Best O(1), average/worst O(n), O(1) space.
