# Heap Sort
## How It Works
Bottom-up max-heapify and repeated root-to-tail extraction sort an array in place.
## Required API
`HeapSort.sort(T[] items, Comparator<T>)`.
## Contract
Sort ascending; not stable; use implicit indices and bottom-up O(n) heap construction; null nonempty input fails cleanly.
## Complexity Targets
All cases O(n log n), O(1) iterative space.
