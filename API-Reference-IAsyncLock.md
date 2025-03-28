# IAsyncLock Interface

## Overview

The `IAsyncLock` interface represents an asynchronous lock that can be used to synchronize access to a shared resource. It provides methods for acquiring and releasing the lock asynchronously, allowing for non-blocking operations in asynchronous workflows.

## Methods

### `ValueTask<IAsyncDisposable> AcquireAsync(TimeSpan? timeout = null, CancellationToken cancellationToken = default)`

Asynchronously acquires the lock.

**Parameters:**

* `timeout` (TimeSpan?, optional): An optional timeout for acquiring the lock. If provided, the method will throw a `TimeoutException` if the lock cannot be acquired within the specified duration. Defaults to `null` (no timeout).
* `cancellationToken` (CancellationToken, optional): An optional cancellation token to cancel the lock acquisition operation. If provided, the method will throw a `TaskCanceledException` if the operation is canceled. Defaults to `default` (no cancellation).

**Returns:**

* `ValueTask<IAsyncDisposable>`: A `ValueTask` that represents the asynchronous acquisition of the lock. The result of the task is an `IAsyncDisposable` instance, which, when disposed, releases the acquired lock.

**Exceptions:**

* `TimeoutException`: Thrown if the lock cannot be acquired within the specified timeout.
* `TaskCanceledException`: Thrown if the lock acquisition is canceled.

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
        await using (await asyncLock.AcquireAsync(TimeSpan.FromSeconds(10), cancellationToken))
        {
            // Critical section: Access shared resource here.
            Console.WriteLine("Lock acquired, accessing shared resource.");
            await Task.Delay(500, cancellationToken); // Simulate work
            Console.WriteLine("Shared resource access complete.");
        }
        Console.WriteLine("Lock released.");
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

**Returns:**

* `ValueTask`: A `ValueTask` that represents the asynchronous release operation.

**Usage Example:**

```csharp
using Async.Locks;
using System.Threading.Tasks;

public async Task ReleaseLockAsync(IAsyncLock asyncLock)
{
    await asyncLock.ReleaseAsync();
    Console.WriteLine("Lock released manually.");
}
```

**Note:** In most scenarios, using `await using` with the `IAsyncDisposable` returned by `AcquireAsync` is preferred for automatic lock release.

## Best Practices

* Always use `await using` to ensure the lock is released, even if exceptions occur.
* Handle `TimeoutException` and `TaskCanceledException` when using timeouts and cancellation.
* Keep critical sections as short as possible to minimize lock contention.
* Avoid holding locks across asynchronous operations that may yield control.

## Related Types

* [AsyncLock](API-Reference-AsyncLock)
* [AsyncLockBase](API-Reference-AsyncLockBase)
* [AsyncLockReleaser<TLock>](API-Reference-AsyncLockReleaser-TLock)
