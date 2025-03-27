# AsyncLock Class

## Overview

The `AsyncLock` class provides an asynchronous lock implementation that can be used to synchronize access to shared resources in asynchronous .NET applications. It builds upon the `AsyncLockBase` class and implements the `IAsyncLock` interface, offering flexible and efficient locking mechanisms.

## Inheritance

* `object`
    * `AsyncLockBase`
        * `AsyncLock`

## Implements

* `IAsyncLock`
* `IAsyncDisposable`
* `IDisposable`

## Constructors

### `AsyncLock(IAsyncLockQueueStrategy? queueStrategy = null)`

Initializes a new instance of the `AsyncLock` class.

**Description:**

This constructor allows you to create an `AsyncLock` instance with an optional custom queue strategy. If no queue strategy is provided, the default `FifoLockQueueStrategy` is used.

**Parameters:**

* `queueStrategy` (IAsyncLockQueueStrategy?, optional): An optional `IAsyncLockQueueStrategy` implementation to use for managing lock acquisition requests. Defaults to `null`, which uses the `FifoLockQueueStrategy`.

**Usage Example:**

```csharp
using Async.Locks;

// Using the default FIFO queue strategy
IAsyncLock asyncLock1 = new AsyncLock();

// Using a custom queue strategy (e.g., LIFO)
IAsyncLock asyncLock2 = new AsyncLock(new LifoLockQueueStrategy());
```

## Methods

### `protected override ValueTask<IAsyncDisposable> AcquireInternalAsync(TimeSpan? timeout, CancellationToken cancellationToken)`

Acquires the lock asynchronously.

**Description:**

This method is an override of the `AcquireInternalAsync` method from `AsyncLockBase`. It handles the asynchronous acquisition of the lock, including timeout and cancellation logic.

**Parameters:**

* `timeout` (TimeSpan?, optional): An optional `TimeSpan` specifying the maximum time to wait for the lock.
* `cancellationToken` (CancellationToken): A `CancellationToken` to cancel the lock acquisition.

**Returns:**

* `ValueTask<IAsyncDisposable>`: A `ValueTask` representing the asynchronous operation. Upon successful acquisition, the task result is an `AsyncLockReleaser<AsyncLock>` that releases the lock when disposed.

**Exceptions:**

* `ArgumentOutOfRangeException`: Thrown if the timeout is less than zero.
* `TimeoutException`: Thrown if the lock acquisition times out.
* `TaskCanceledException`: Thrown if the lock acquisition is canceled.

### `protected override ValueTask ReleaseInternalAsync()`

Releases the lock asynchronously.

**Description:**

This method is an override of the `ReleaseInternalAsync` method from `AsyncLockBase`. It handles the asynchronous release of the lock.

**Returns:**

* `ValueTask`: A `ValueTask` representing the asynchronous release operation.

### `protected override void Dispose(bool disposing)`

Disposes the resources used by the `AsyncLock` class.

**Description:**

This method is an override of the `Dispose` method from `AsyncLockBase`. It handles the disposal of the `SemaphoreSlim` used internally by the `AsyncLock`.

**Parameters:**

* `disposing` (bool): A boolean value indicating whether the method is being called from the `Dispose` method.

## Usage Examples

```csharp
using Async.Locks;
using System;
using System.Threading;
using System.Threading.Tasks;

public async Task UseAsyncLockExampleAsync(CancellationToken cancellationToken)
{
    IAsyncLock asyncLock = new AsyncLock();

    try
    {
        await using (await asyncLock.AcquireAsync(TimeSpan.FromSeconds(5), cancellationToken))
        {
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

## Related Types

* [IAsyncLock](API-Reference-IAsyncLock)
* [AsyncLockBase](API-Reference-AsyncLockBase)
* [AsyncLockReleaser<TLock>](API-Reference-AsyncLockReleaser)
* [IAsyncLockQueueStrategy](API-Reference-IAsyncLockQueueStrategy)
* [FifoLockQueueStrategy](API-Reference-FifoLockQueueStrategy)
