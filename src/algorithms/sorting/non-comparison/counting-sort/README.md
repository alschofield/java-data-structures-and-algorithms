# Counting Sort
## How It Works
Counts and prefix sums place bounded integer keys without comparisons.
## Required API
`CountingSort.sort(int[] items, int keyLimit)`.
## Contract
Keys must be `[0,keyLimit)`; use a size-k count array and stable output placement; no comparisons; invalid keys or allocation failure leave input unchanged.
## Complexity Targets
All cases O(n+k), O(n+k) auxiliary space.
