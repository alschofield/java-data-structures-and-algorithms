# Prefix Trie
## How It Works
Character paths share prefixes and an end marker distinguishes keys from waypoints.
## Required API
`PrefixTrie`: constructor; `insert(String)`, `contains(String)`, `startsWith(String)`, `remove(String)`, `size()`.
## Contract
Duplicate insert is idempotent; whole-key and prefix queries differ; empty string is a valid prefix; remove prunes only dead paths and absent removal changes nothing.
## Complexity Targets
All key operations O(m), independent of key count; O(total stored characters) worst-case space.
