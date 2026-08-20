# Selection Sort
## How It Works
Repeatedly select the smallest remaining item into a growing sorted prefix.
## Required API
`SelectionSort.sort(T[] items, Comparator<T>)`.
## Contract
Sort ascending in place; use at most n-1 swaps; classic swap form is not stable; null nonempty input fails cleanly.
## Complexity Targets
All cases O(n^2), O(1) space.
