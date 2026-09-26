# Merge Sort

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Recursively sort halves and merge them through an auxiliary buffer.

## Required API

`MergeSort.sort(T[] items, Comparator<T>)`.

## Contract

Sort the supplied `T[]` ascending under the comparator, retaining the same element references. The sort is stable by choosing from the left run on comparator ties. Allocate the O(n) auxiliary storage before writing the input so allocation failure cannot leave a partial sort. A null array or comparator throws `NullPointerException` before mutation; an empty array is valid.

## Complexity Targets

All cases O(n log n); O(n) buffer plus O(log n) recursion space.

## Verification

Verify stable merging of uneven runs, reference-preserving output, null-argument exceptions, and no partial mutation when auxiliary allocation fails.
