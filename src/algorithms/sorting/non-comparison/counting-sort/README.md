# Counting Sort

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Counts and prefix sums place bounded integer keys without comparisons.

## Required API

`CountingSort.sort(int[] items, int keyLimit)`.

## Contract

Sort the supplied primitive array in place. Every key must be in `[0, keyLimit)` and `keyLimit` must be nonnegative; invalid keys or a negative limit throw `IllegalArgumentException` before mutation. Use a `keyLimit`-length count array and stable output placement without comparisons. Validate range and allocate all auxiliary arrays before writing `items`; calculations for count-array size and prefix totals must not silently overflow `int`.

## Complexity Targets

All cases O(n+k), O(n+k) auxiliary space.

## Verification

Verify bounded-key sorting, stable placement, invalid-key and invalid-limit exceptions with unchanged input, and overflow-safe sizing.
