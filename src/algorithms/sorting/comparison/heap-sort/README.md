# Heap Sort

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Bottom-up max-heapify and repeated root-to-tail extraction sort an array in place.

## Required API

`HeapSort.sort(T[] items, Comparator<T>)`.

## Contract

Sort the supplied `T[]` ascending in place under the comparator, retaining the same element references. The sort is not stable. Use implicit array indices and bottom-up O(n) heap construction. Child-index arithmetic must not overflow `int` before bounds checks. A null array or comparator throws `NullPointerException` before mutation; an empty array is valid.

## Complexity Targets

All cases O(n log n), O(1) iterative space.

## Verification

Verify bottom-up heapification, sorted output with equal references, instability, null-argument exceptions, and in-place mutation.
