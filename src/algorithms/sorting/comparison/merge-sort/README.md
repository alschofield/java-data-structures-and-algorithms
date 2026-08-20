# Merge Sort
## How It Works
Recursively sort halves and merge them through an auxiliary buffer.
## Required API
`MergeSort.sort(T[] items, Comparator<T>)`.
## Contract
Sort ascending and stably by choosing from the left run on ties; allocate O(n) auxiliary storage; allocation failure leaves input unmodified; null nonempty input fails cleanly.
## Complexity Targets
All cases O(n log n); O(n) buffer plus O(log n) recursion space.
