# Radix Sort

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Stable least-significant-digit counting passes order fixed-width unsigned integer keys.

## Required API

`RadixSort.sort(int[] items)`.

## Contract

Sort the supplied `int[]` in place by treating each value as an unsigned fixed-width key. Process least-significant digit to most-significant digit with a stable fixed-radix counting pass, preserve equal-value order, and reuse auxiliary storage across passes. Allocate auxiliary storage before writing the input; digit extraction and place-value progression must not overflow. A null array throws `NullPointerException` before mutation; an empty array is valid.

## Complexity Targets

All cases O(d(n+k)), O(n+k) auxiliary space.

## Verification

Verify stable LSD passes, equal values, unsigned ordering, auxiliary-buffer reuse, null-array exception, and no partial mutation when allocation fails.
