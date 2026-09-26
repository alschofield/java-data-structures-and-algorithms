# Stack

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

An array-backed LIFO keeps its top at the final used index and grows geometrically.

## Required API

`Stack<T>`: constructor; `push(T)`, `pop()`, `peek()`, `size()`, `isEmpty()`.

## Contract

`Stack<T>` stores and returns the same object references, including `null`. `push` mutates the stack; `pop` returns and removes the most recently pushed value; `peek` returns it without mutation. `pop` and `peek` on an empty stack throw `NoSuchElementException` and leave the stack unchanged. Capacity growth must occur before mutation so a failed allocation cannot publish a partial push.

## Complexity Targets

Push amortized O(1); pop/peek/size/isEmpty O(1); O(n) contiguous space.

## Verification

Verify LIFO order, `null`, empty-operation exceptions and unchanged size, and growth.
