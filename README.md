# Data Structures and Algorithms in Java

The `src/` taxonomy mirrors the canonical C curriculum's 26 applicable leaves. Every one has a contract README and a generated JUnit test-first scaffold under the matching `tests/` path. No production Java source is supplied.

`ArrayList<T>` is the native dynamic-sequence baseline and is not a separate curriculum exercise. It may be used where a topic needs contiguous backing storage.

## Verification

`mvn test` intentionally fails to compile until the documented production APIs exist. Implement topics from first principles: do not delegate a learning structure or algorithm to JDK collections, search utilities, or sorting utilities except for `ArrayList<T>` as the allowed native dynamic-sequence baseline.
