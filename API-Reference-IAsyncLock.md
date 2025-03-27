# IAsyncLock Interface

**Relative URL:** `API-Reference-IAsyncLock`

## Overview

The `IAsyncLock` interface defines the contract for asynchronous lock implementations within the `Async.Locks` library. It provides a standardized way to acquire and release locks in asynchronous contexts, ensuring safe access to shared resources.

## Methods

### `ValueTask<IAsyncDisposable> AcquireAsync(TimeSpan? timeout = null, CancellationToken cancellationToken = default)`

Asynchronously attempts to acquire the lock.

**Description:**

This method initiates an asynchronous operation to acquire the lock. It returns a `ValueTask` that, when completed, yields an `IAsyncDisposable` instance. Disposing this `IAsyncDisposable` releases the acquired lock.

**Parameters:**

* `timeout` (TimeSpan?, optional): An optional `TimeSpan` specifying the maximum time to wait for the lock to become available. If `null` (default), the method will wait indefinitely.
* `cancellationToken` (CancellationToken, optional): An optional `CancellationToken` that can be used to cancel the lock acquisition attempt. If cancellation is requested, a `TaskCanceledException` will be thrown.

**Returns:**

* `ValueTask<IAsyncDisposable>`: A `ValueTask` representing the asynchronous operation. Upon successful acquisition, the task result is an `IAsyncDisposable` that releases the lock when disposed.

**Exceptions:**

* `TimeoutException`: Thrown if the lock acquisition times out (when a `timeout` is provided).
* `TaskCanceledException`: Thrown if the lock acquisition is canceled via the `cancellationToken`.

**Usage Example:**

```csharp
using Async.Locks;
using System;
using System.Threading;
using System.Threading.Tasks;

public async Task UseAsyncLockAsync(IAsyncLock asyncLock, CancellationToken cancellationToken)
{
    try
    {
        await using (await asyncLock.AcquireAsync(TimeSpan.FromSeconds(5), cancellationToken))
        {
            // Critical section: Access shared resource safely.
            Console.WriteLine("Lock acquired, accessing shared resource.");
            await Task.Delay(1000, cancellationToken); // Simulate work
            Console.WriteLine("Shared resource access complete.");
        }
        Console.WriteLine("Lock released automatically.");
    }
    catch (TimeoutException)
    {
        Console.WriteLine("Lock acquisition timed out.");
    }
    catch (TaskCanceledException)
    {
        Console.WriteLine("Lock acquisition canceled.");
    }
}
```

### `ValueTask ReleaseAsync()`

Asynchronously releases the lock.

**Description:**

This method releases the lock asynchronously. It should be used when the critical section protected by the lock is complete. However, the use of `await using` with the `IAsyncDisposable` returned by `AcquireAsync()` is the recommended practice for automatic lock release.

**Returns:**

* `ValueTask`: A `ValueTask` representing the asynchronous release operation.

**Usage Example:**

```csharp
using Async.Locks;
using System.Threading.Tasks;

public async Task ReleaseLockManuallyAsync(IAsyncLock asyncLock)
{
    await asyncLock.ReleaseAsync();
    Console.WriteLine("Lock released manually.");
}
```

**Note:** Manual release is typically only necessary in very specific scenarios.

## Best Practices

* **Automatic Release:** Prefer using `await using` with the `IAsyncDisposable` returned by `AcquireAsync()` to ensure automatic lock release and prevent resource leaks.
* **Timeout and Cancellation:** Use timeouts and cancellation tokens to prevent deadlocks and improve responsiveness.
* **Short Critical Sections:** Keep critical sections as short as possible to minimize lock contention.
* **Error Handling:** Properly handle `TimeoutException` and `TaskCanceledException` when using timeouts and cancellation.
* **Avoid Long-Running Operations:** Avoid performing long-running or blocking operations within critical sections.

## Related Types

* [AsyncLock](API-Reference-AsyncLock)
* [AsyncLockBase](API-Reference-AsyncLockBase)
* [AsyncLockReleaser<TLock>](API-Reference-AsyncLockReleaser)
