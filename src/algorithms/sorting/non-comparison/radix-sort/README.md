# Radix Sort
## How It Works
Stable least-significant-digit counting passes order fixed-width unsigned integer keys.
## Required API
`RadixSort.sort(int[] items)`.
## Contract
Process LSD to MSD with a stable fixed-radix inner counting sort; preserve equal order; reuse auxiliary storage; allocation failure leaves input unchanged.
## Complexity Targets
All cases O(d(n+k)), O(n+k) auxiliary space.
