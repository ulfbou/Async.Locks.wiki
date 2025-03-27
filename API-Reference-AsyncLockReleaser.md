# AsyncLockReleaser<TLock> Struct

## Overview

The `AsyncLockReleaser<TLock>` struct represents a releaser for an asynchronous lock. It implements `IAsyncDisposable` and is designed to automatically release the lock when disposed. **This struct is typically used internally by the `Async.Locks` library and is rarely interacted with directly by developers.**

## Generic Type Parameter

* `TLock`: The type of the asynchronous lock that this releaser is associated with. Must implement `IAsyncLock`.

## Inheritance

* `ValueType`
    * `AsyncLockReleaser<TLock>`

## Implements

* `IAsyncDisposable`

## Constructors

### `AsyncLockReleaser(TLock asyncLock)`

Initializes a new instance of the `AsyncLockReleaser<TLock>` struct.

**Description:**

This constructor creates an `AsyncLockReleaser<TLock>` instance associated with the provided `IAsyncLock`. The `asyncLock` parameter must not be `null`.

**Parameters:**

* `asyncLock` (TLock): The `IAsyncLock` to release when this releaser is disposed.

**Exceptions:**

* `ArgumentNullException`: Thrown if `asyncLock` is `null`.

**Demonstration Example (For Illustrative Purposes Only):**

```csharp
using Async.Locks;
using System;
using System.Threading.Tasks;

public async Task DemonstrateAsyncLockReleaserAsync(IAsyncLock asyncLock)
{
    var releaser = await asyncLock.AcquireAsync(); // get releaser
    try
    {
        // Critical section
        Console.WriteLine("Lock acquired, accessing shared resource.");
        await Task.Delay(500); // Simulate work
        Console.WriteLine("Shared resource access complete.");
    }
    finally
    {
        await releaser.DisposeAsync(); // Manually dispose, usually not necessary.
    }
}
```

## Methods

### `ValueTask DisposeAsync()`

Releases the lock asynchronously.

**Description:**

This method releases the associated `IAsyncLock` asynchronously by calling its `ReleaseAsync()` method.

**Returns:**

* `ValueTask`: A `ValueTask` representing the asynchronous release operation.

**Recommended Usage:**

**In almost all cases, you should use `await using` to automatically dispose the `AsyncLockReleaser<TLock>` and release the lock when the critical section is complete.**

```csharp
using Async.Locks;
using System.Threading.Tasks;

public async Task UseAsyncLockReleaserWithUsingAsync(IAsyncLock asyncLock)
{
    await using (await asyncLock.AcquireAsync())
    {
        // Critical section
        Console.WriteLine("Lock acquired, accessing shared resource.");
        await Task.Delay(500); // Simulate work
        Console.WriteLine("Shared resource access complete.");
    } // releaser is disposed automatically.
}
```

## Best Practices

* **Automatic Disposal:** **Always use `await using`** to automatically dispose the `AsyncLockReleaser<TLock>` and release the lock. This ensures that locks are always released, even in the presence of exceptions.
* **Avoid Manual Disposal:** Manual disposal of the `AsyncLockReleaser<TLock>` is generally unnecessary and should be avoided when using `await using`.

## Related Types

* [IAsyncLock](API-Reference-IAsyncLock)
* [AsyncLock](API-Reference-AsyncLock)
* [AsyncLockBase](API-Reference-AsyncLockBase)
