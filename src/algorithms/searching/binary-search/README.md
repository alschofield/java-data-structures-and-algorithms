# Binary Search
## How It Works
Sorted input permits midpoint comparisons to halve the candidate window.
## Required API
`BinarySearch.indexOf(T[] items, T key, Comparator<T>)` returning `OptionalInt`.
## Contract
Requires ascending input but never validates or sorts it; use overflow-safe midpoint arithmetic; duplicates may return any match; empty or null input is not found; never mutate input.
## Complexity Targets
Best O(1), average/worst O(log n), iterative O(1) space.
