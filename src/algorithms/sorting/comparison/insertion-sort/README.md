# Insertion Sort
## How It Works
Each new item is shifted left through a sorted prefix until correctly placed.
## Required API
`InsertionSort.sort(T[] items, Comparator<T>)`.
## Contract
Sort ascending in place; shift only strictly greater values to remain stable; adapt to nearly sorted input; null nonempty input fails cleanly.
## Complexity Targets
Best O(n), average/worst O(n^2), O(1) space.
