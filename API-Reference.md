# API Reference

This page provides detailed API documentation for the `Async.Locks` library, serving as a comprehensive resource for developers looking to understand and utilize its various components.

## Interfaces

### `IAsyncLock`

```csharp
public interface IAsyncLock : IAsyncDisposable
```

Represents an asynchronous lock that can be used to synchronize access to a resource.

**Methods:**

* `ValueTask<IAsyncDisposable> AcquireAsync(TimeSpan? timeout = null, CancellationToken cancellationToken = default)`
    * Asynchronously acquires the lock.
    * **Parameters:**
        * `timeout`: Optional timeout for acquiring the lock.
        * `cancellationToken`: Optional cancellation token to cancel the operation.
    * **Returns:** A `ValueTask` that represents the acquisition of the lock. The result of the task is an `IAsyncDisposable` that releases the lock when disposed.
* `ValueTask ReleaseAsync()`
    * Asynchronously releases the lock.
    * **Returns:** A `ValueTask` that represents the asynchronous operation.

### `IAsyncLockQueueStrategy`

```csharp
public interface IAsyncLockQueueStrategy
```

Defines a strategy for queuing asynchronous lock acquisition requests. Specialized implementations can change the queuing behavior (FIFO, LIFO, priority, etc.).

**Methods:**

* `void Enqueue(TaskCompletionSource<IAsyncDisposable> tcs)`
    * Enqueues a task completion source representing a lock acquisition request.
    * **Parameters:**
        * `tcs`: The task completion source to enqueue.
* `bool TryDequeue(out TaskCompletionSource<IAsyncDisposable>? tcs)`
    * Attempts to dequeue a task completion source representing a lock acquisition request.
    * **Parameters:**
        * `tcs`: When this method returns, contains the dequeued task completion source if the operation succeeded, or null if it failed.
    * **Returns:** `true` if a task completion source was successfully dequeued; otherwise, `false`.

## Classes

### `AsyncLockBase`

```csharp
public abstract class AsyncLockBase : IAsyncLock, IDisposable
```

A base class for implementing specialized asynchronous locks.

**Events:**

* `event Action? OnLockAcquired`
    * Occurs when the lock is acquired.
* `event Action? OnLockReleased`
    * Occurs when the lock is released.
* `event Action? OnLockTimeout`
    * Occurs when the lock acquisition times out.
* `event Action? OnLockCancelled`
    * Occurs when the lock acquisition is canceled.

**Protected Methods:**

* `void InvokeLockAcquired()`
    * Invokes the `OnLockAcquired` event.
* `void InvokeLockReleased()`
    * Invokes the `OnLockReleased` event.
* `void InvokeLockTimeout()`
    * Invokes the `OnLockTimeout` event.
* `void InvokeLockCancelled()`
    * Invokes the `OnLockCancelled` event.
* `ValueTask<IAsyncDisposable> AcquireInternalAsync(TimeSpan? timeout, CancellationToken cancellationToken)`
    * Acquires the lock asynchronously.
* `ValueTask ReleaseInternalAsync()`
    * Releases the lock asynchronously.
* `void Dispose(bool disposing)`
    * Disposes the lock.

**Public Methods:**

* `ValueTask<IAsyncDisposable> AcquireAsync(TimeSpan? timeout = null, CancellationToken cancellationToken = default)`
    * Asynchronously acquires the lock.
* `ValueTask ReleaseAsync()`
    * Asynchronously releases the lock.
* `ValueTask DisposeAsync()`
    * Disposes the lock asynchronously.
* `void Dispose()`
    * Disposes the lock.

### `AsyncLock`

```csharp
public class AsyncLock : AsyncLockBase, IAsyncLock
```

Represents an asynchronous lock that can be used to synchronize access to a resource.

**Constructors:**

* `AsyncLock(IAsyncLockQueueStrategy? queueStrategy = null)`
    * Initializes a new instance of the `AsyncLock` class.
    * **Parameters:**
        * `queueStrategy`: Optional queue strategy to use for managing lock requests.

**Protected Methods:**

* `ValueTask<IAsyncDisposable> AcquireInternalAsync(TimeSpan? timeout, CancellationToken cancellationToken)`
    * Acquires the lock asynchronously.
* `ValueTask ReleaseInternalAsync()`
    * Releases the lock asynchronously.
* `void Dispose(bool disposing)`
    * Disposes the resources used by the `AsyncLock` class.

### `AsyncLockReleaser<TLock>`

```csharp
public readonly struct AsyncLockReleaser<TLock> : IAsyncDisposable where TLock : IAsyncLock
```

Represents a releaser that releases the lock when disposed.

**Constructors:**

* `AsyncLockReleaser(TLock asyncLock)`
    * Initializes a new instance of the `AsyncLockReleaser<TLock>` structure.

**Methods:**

* `ValueTask DisposeAsync()`
    * Releases the lock asynchronously.

### `FifoLockQueueStrategy`

```csharp
public class FifoLockQueueStrategy : IAsyncLockQueueStrategy
```

A basic FIFO implementation of `IAsyncLockQueueStrategy`.

**Methods:**

* `void Enqueue(TaskCompletionSource<IAsyncDisposable> tcs)`
    * Enqueues a task completion source.
* `bool TryDequeue(out TaskCompletionSource<IAsyncDisposable>? tcs)`
    * Attempts to dequeue a task completion source.

This API reference provides a detailed overview of the core components of the `Async.Locks` library. For further examples and usage scenarios, please refer to the [Usage](Usage) and [Advanced Usage](Advanced-Usage) pages.
