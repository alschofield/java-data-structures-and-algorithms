# Linear Search

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Sequentially compare each item until the first match or exhaustion.

## Required API

`LinearSearch.indexOf(T[] items, T key, Comparator<T>)` returning `OptionalInt`.

## Contract

`T` is compared only through the supplied comparator; the array elements and key are passed by reference and never replaced. Works on unsorted input and returns the first comparator-equal index. A `null` array returns `OptionalInt.empty()`; a non-null comparator is required and a null comparator throws `NullPointerException`. Empty input returns `OptionalInt.empty()`. The method never mutates the input array.

## Complexity Targets

Best O(1), average/worst O(n), O(1) space.

## Verification

Verify unsorted input, the first of duplicate matches, absent and empty input, null-array handling, and reference-preserving non-mutation.
