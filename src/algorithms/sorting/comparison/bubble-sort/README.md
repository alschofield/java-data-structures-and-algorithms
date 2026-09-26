# Bubble Sort

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Adjacent swaps carry the largest unsorted value to the tail on each pass.

## Required API

`BubbleSort.sort(T[] items, Comparator<T>)`.

## Contract

Sort the supplied `T[]` ascending in place under the comparator, retaining the same element references. The sort is stable because comparator-equal elements are never swapped. Stop after a zero-swap pass. A null array or comparator throws `NullPointerException` before mutation; an empty array is valid.

## Complexity Targets

Best O(n), average/worst O(n^2), O(1) space.

## Verification

Verify sorted output, stable equal references, early exit on sorted input, null-argument exceptions, and in-place mutation.
