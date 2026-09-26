# Binary Search

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Sorted input permits midpoint comparisons to halve the candidate window.

## Required API

`BinarySearch.indexOf(T[] items, T key, Comparator<T>)` returning `OptionalInt`.

## Contract

`T` is compared only through the supplied comparator; array elements and the key are passed by reference and never replaced. Input must already be ascending under that comparator; the method neither validates nor sorts it. Compute the midpoint without overflowing `int` (for example, from the interval width). Duplicates may return any comparator-equal index. A `null` array or empty input returns `OptionalInt.empty()`; a null comparator throws `NullPointerException`. The method never mutates the input array.

## Complexity Targets

Best O(1), average/worst O(log n), iterative O(1) space.

## Verification

Verify lower and upper boundaries, duplicate matches, absent and empty input, null-array handling, comparator ordering, and non-mutation.
