# Selection Sort

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Repeatedly select the smallest remaining item into a growing sorted prefix.

## Required API

`SelectionSort.sort(T[] items, Comparator<T>)`.

## Contract

Sort the supplied `T[]` ascending in place under the comparator, retaining the same element references. Use at most `n - 1` swaps. The classic selection-and-swap form is not stable. A null array or comparator throws `NullPointerException` before mutation; an empty array is valid.

## Complexity Targets

All cases O(n^2), O(1) space.

## Verification

Verify sorted output, at most `n - 1` swaps, instability for equal references, null-argument exceptions, and in-place mutation.
