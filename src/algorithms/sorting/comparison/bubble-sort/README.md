# Bubble Sort
## How It Works
Adjacent swaps carry the largest unsorted value to the tail on each pass.
## Required API
`BubbleSort.sort(T[] items, Comparator<T>)`.
## Contract
Sort ascending in place; stable by never swapping equals; terminate after a zero-swap pass; null nonempty input fails cleanly.
## Complexity Targets
Best O(n), average/worst O(n^2), O(1) space.
