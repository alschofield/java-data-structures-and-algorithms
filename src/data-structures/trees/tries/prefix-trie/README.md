# Prefix Trie

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

Character paths share prefixes and an end marker distinguishes keys from waypoints.

## Required API

`PrefixTrie`: constructor; `insert(String)`, `contains(String)`, `startsWith(String)`, `remove(String)`, `size()`.

## Contract

Keys are Java `String` values and are retained only through their characters, not as node keys. A null key throws `NullPointerException` before mutation. Duplicate `insert` is idempotent; whole-key and prefix queries differ; the empty string is a valid prefix. `remove` returns no value, prunes only dead paths, and leaves the trie unchanged for an absent key. This API does not state that the empty string itself is a storable key.

## Complexity Targets

All key operations O(m), independent of key count; O(total stored characters) worst-case space.

## Verification

Verify duplicate insertion, exact-key versus prefix queries, empty-prefix behavior, removing a key that shares a prefix, and absent removal.
