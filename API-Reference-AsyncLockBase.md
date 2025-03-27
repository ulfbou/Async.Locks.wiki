# AsyncLockBase Class

## Overview

The `AsyncLockBase` class serves as an abstract base class for implementing asynchronous locks in the `Async.Locks` library. It provides a common foundation for lock implementations, including asynchronous acquisition and release, disposal, and event handling.

## Inheritance

* `object`
    * `AsyncLockBase`

## Implements

* `IAsyncLock`
* `IDisposable`

## Events

### `event Action? OnLockAcquired`

Occurs when the lock is acquired.

**Description:**

This event is raised after the lock has been successfully acquired. Subscribers can use this event to perform actions that should occur immediately after lock acquisition.

### `event Action? OnLockReleased`

Occurs when the lock is released.

**Description:**

This event is raised after the lock has been released. Subscribers can use this event to perform actions that should occur immediately after lock release.

### `event Action? OnLockTimeout`

Occurs when the lock acquisition times out.

**Description:**

This event is raised if the lock acquisition attempt times out (when a timeout is provided). Subscribers can use this event to handle timeout scenarios.

### `event Action? OnLockCancelled`

Occurs when the lock acquisition is canceled.

**Description:**

This event is raised if the lock acquisition is canceled via a `CancellationToken`. Subscribers can use this event to handle cancellation scenarios.

## Protected Methods

### `protected void InvokeLockAcquired()`

Invokes the `OnLockAcquired` event.

**Description:**

This method raises the `OnLockAcquired` event.

### `protected void InvokeLockReleased()`

Invokes the `OnLockReleased` event.

**Description:**

This method raises the `OnLockReleased` event.

### `protected void InvokeLockTimeout()`

Invokes the `OnLockTimeout` event.

**Description:**

This method raises the `OnLockTimeout` event.

### `protected void InvokeLockCancelled()`

Invokes the `OnLockCancelled` event.

**Description:**

This method raises the `OnLockCancelled` event.

### `protected abstract ValueTask<IAsyncDisposable> AcquireInternalAsync(TimeSpan? timeout, CancellationToken cancellationToken)`

Acquires the lock asynchronously.

**Description:**

This abstract method must be implemented by derived classes to handle the asynchronous acquisition of the lock.

**Parameters:**

* `timeout` (TimeSpan?, optional): An optional `TimeSpan` specifying the maximum time to wait for the lock.
* `cancellationToken` (CancellationToken): A `CancellationToken` to cancel the lock acquisition.

**Returns:**

* `ValueTask<IAsyncDisposable>`: A `ValueTask` representing the asynchronous operation. Upon successful acquisition, the task result is an `IAsyncDisposable` that releases the lock when disposed.

### `protected abstract ValueTask ReleaseInternalAsync()`

Releases the lock asynchronously.

**Description:**

This abstract method must be implemented by derived classes to handle the asynchronous release of the lock.

**Returns:**

* `ValueTask`: A `ValueTask` representing the asynchronous release operation.

### `protected abstract void Dispose(bool disposing)`

Disposes the resources used by the lock.

**Description:**

This abstract method must be implemented by derived classes to handle the disposal of resources.

**Parameters:**

* `disposing` (bool): A boolean value indicating whether the method is being called from the `Dispose` method.

## Public Methods

### `async ValueTask<IAsyncDisposable> AcquireAsync(TimeSpan? timeout = null, CancellationToken cancellationToken = default)`

Asynchronously acquires the lock.

**Description:**

This method provides a public interface for acquiring the lock asynchronously. It calls the `AcquireInternalAsync` method, after checking if the object is disposed.

**Parameters:**

* `timeout` (TimeSpan?, optional): An optional `TimeSpan` specifying the maximum time to wait for the lock.
* `cancellationToken` (CancellationToken, optional): A `CancellationToken` to cancel the lock acquisition.

**Returns:**

* `ValueTask<IAsyncDisposable>`: A `ValueTask` representing the asynchronous operation. Upon successful acquisition, the task result is an `IAsyncDisposable` that releases the lock when disposed.

**Exceptions:**

* `ObjectDisposedException`: Thrown if the lock has been disposed.

### `ValueTask ReleaseAsync()`

Asynchronously releases the lock.

**Description:**

This method provides a public interface for releasing the lock asynchronously. It calls the `ReleaseInternalAsync` method, after checking if the object is disposed.

**Returns:**

* `ValueTask`: A `ValueTask` representing the asynchronous release operation.

**Exceptions:**

* `ObjectDisposedException`: Thrown if the lock has been disposed.

### `virtual async ValueTask DisposeAsync()`

Disposes the lock asynchronously.

**Description:**

This method disposes the lock asynchronously.

### `void Dispose()`

Disposes the lock.

**Description:**

This method disposes the lock synchronously.

## Usage Example

```csharp
// This is an abstract class, so you cannot instantiate it directly.
// You must create a derived class to use it.
```

## Related Types

* [AsyncLock](API-Reference-AsyncLock)
* [IAsyncLock](API-Reference-IAsyncLock)
* [AsyncLockReleaser<TLock>](API-Reference-AsyncLockReleaser)
