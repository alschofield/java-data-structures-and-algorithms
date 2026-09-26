# Quick Sort

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Partition around a defended pivot, then recursively sort the two sides.

## Required API

`QuickSort.sort(T[] items, Comparator<T>)`.

## Contract

Sort the supplied `T[]` ascending in place under the comparator, retaining the same element references. The sort is not stable. Select a median-of-three or randomized pivot rather than a fixed end pivot, and partition equal-heavy input so recursion does not become unbounded for equal values. A null array or comparator throws `NullPointerException` before mutation; an empty array is valid.

## Complexity Targets

Best/average O(n log n), worst O(n^2), expected O(log n) recursion space.

## Verification

Verify sorted, reverse-sorted, and equal-heavy inputs; reference-preserving in-place mutation; null-argument exceptions; and pivot defense.
