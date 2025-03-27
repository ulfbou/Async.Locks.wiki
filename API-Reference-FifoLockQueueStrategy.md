# FifoLockQueueStrategy Class

**Relative URL:** `API-Reference-FifoLockQueueStrategy`

## Overview

The `FifoLockQueueStrategy` class implements the `IAsyncLockQueueStrategy` interface and provides a First-In-First-Out (FIFO) queuing mechanism for managing asynchronous lock acquisition requests. **This class is primarily used internally by the `Async.Locks` library and is rarely interacted with directly by developers.** It ensures that lock requests are granted in the order they are received.

## Inheritance

* `object`
    * `FifoLockQueueStrategy`

## Implements

* `IAsyncLockQueueStrategy`

## Constructors

### `FifoLockQueueStrategy()`

Initializes a new instance of the `FifoLockQueueStrategy` class.

**Description:**

This constructor creates a new `FifoLockQueueStrategy` instance.

**Note:** This constructor is used internally by the `AsyncLock` class.

## Methods

### `void Enqueue(TaskCompletionSource<IAsyncDisposable> tcs)`

Enqueues a task completion source representing a lock acquisition request.

**Description:**

This method adds a `TaskCompletionSource<IAsyncDisposable>` to the queue. The `TaskCompletionSource` represents an asynchronous lock acquisition request.

**Parameters:**

* `tcs` (TaskCompletionSource<IAsyncDisposable>): The `TaskCompletionSource<IAsyncDisposable>` to enqueue.

**Note:** This method is used internally by the `AsyncLock` class.

### `bool TryDequeue(out TaskCompletionSource<IAsyncDisposable>? tcs)`

Attempts to dequeue a task completion source representing a lock acquisition request.

**Description:**

This method attempts to dequeue a `TaskCompletionSource<IAsyncDisposable>` from the queue. If the queue is not empty, it removes and returns the first enqueued `TaskCompletionSource`.

**Parameters:**

* `tcs` (out TaskCompletionSource<IAsyncDisposable>?): When this method returns, contains the dequeued `TaskCompletionSource<IAsyncDisposable>` if the operation succeeded, or `null` if it failed.

**Returns:**

* `bool`: `true` if a `TaskCompletionSource<IAsyncDisposable>` was successfully dequeued; otherwise, `false`.

**Note:** This method is used internally by the `AsyncLock` class.

## Usage Notes

* The `FifoLockQueueStrategy` ensures that lock requests are processed in the order they are received, providing fairness and preventing starvation.
* This strategy is the default queue strategy used by the `AsyncLock` class when no custom strategy is provided.
* **Developers typically do not need to interact with this class directly.**

## Related Types

* [IAsyncLockQueueStrategy](API-Reference-IAsyncLockQueueStrategy)
* [AsyncLock](API-Reference-AsyncLock)
