# Queue

## Implementation Status

Target scaffold. Production behavior is not claimed until the learner-owned implementation and its verification are complete.

## How It Works

An array-backed circular buffer keeps independent wrapped head and tail indexes.

## Required API

`Queue<T>`: constructor; `enqueue(T)`, `dequeue()`, `peek()`, `size()`, `isEmpty()`.

## Contract

`Queue<T>` stores and returns the same object references, including `null`. `enqueue` mutates at the tail; `dequeue` returns and removes the oldest value; `peek` returns it without mutation. `dequeue` and `peek` on an empty queue throw `NoSuchElementException` and leave the queue unchanged. Capacity growth must complete before a new element becomes visible, and dequeue must not shift the remaining elements.

## Complexity Targets

Enqueue amortized O(1); dequeue/peek/size/isEmpty O(1); O(n) contiguous space.

## Verification

Verify FIFO order, wraparound before and after growth, `null`, and empty-operation exceptions with unchanged state.
