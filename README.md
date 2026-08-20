# Data Structures and Algorithms in Java

The `src/` taxonomy mirrors the canonical C curriculum exactly. Every one of its 27 leaves has a contract README and a generated JUnit test-first scaffold under the matching `tests/` path. No production Java source is supplied.

## Verification

`mvn test` intentionally fails to compile until the documented production APIs exist. Implement topics from first principles: do not delegate a learning structure or algorithm to JDK collections, search utilities, or sorting utilities.
