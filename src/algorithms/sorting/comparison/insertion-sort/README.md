# Insertion Sort

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Each new item is shifted left through a sorted prefix until correctly placed.

## Required API

`InsertionSort.sort(T[] items, Comparator<T>)`.

## Contract

Sort the supplied `T[]` ascending in place under the comparator, retaining the same element references. Shift only elements strictly greater than the held value, preserving comparator-equal order. A null array or comparator throws `NullPointerException` before mutation; an empty array is valid.

## Complexity Targets

Best O(n), average/worst O(n^2), O(1) space.

## Verification

Verify stable equal references, nearly sorted input, null-argument exceptions, and in-place mutation.
