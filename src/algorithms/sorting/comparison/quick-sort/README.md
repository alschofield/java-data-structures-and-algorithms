# Quick Sort
## How It Works
Partition around a defended pivot, then recursively sort the two sides.
## Required API
`QuickSort.sort(T[] items, Comparator<T>)`.
## Contract
Sort ascending in place; not stable; use median-of-three or randomized pivots, not fixed ends; handle equal-heavy input without unbounded recursion; null nonempty input fails cleanly.
## Complexity Targets
Best/average O(n log n), worst O(n^2), expected O(log n) recursion space.
