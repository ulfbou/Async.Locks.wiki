# Release Notes

This page contains the release notes for Async.Locks.

---

## v0.1.0 - Initial Release

**New Features:**

* **AsyncLock Class:**
    * Provides an asynchronous locking mechanism for .NET.
    * Allows asynchronous acquisition and release of a lock to synchronize access to shared resources.
    * Supports optional timeout and cancellation during lock acquisition.
    * Implements the `IAsyncLock` interface.
    * Uses `SemaphoreSlim` for internal synchronization.
    * Supports customizable queue strategies for managing lock requests via the `IAsyncLockQueueStrategy` interface (defaulting to FIFO).
    * Provides `ArgumentOutOfRangeException`, `TimeoutException`, and `TaskCanceledException` for appropriate error handling.
    * Provides events `LockAcquired`, `LockReleased`, `LockTimeout`, and `LockCancelled` to notify when a lock changes state.
    * Implements `IDisposable` pattern.
* **AsyncLockBase Class:**
    * Provides a base for implementing specialized asynchronous locks.
    * Defines common events (`OnLockAcquired`, `OnLockReleased`, `OnLockTimeout`, `OnLockCancelled`) and methods (`InvokeLockAcquired`, `InvokeLockReleased`, `InvokeLockTimeout`, `InvokeLockCancelled`).
    * Provides abstract methods `AcquireInternalAsync` and `ReleaseInternalAsync` for derived classes to implement lock acquisition and release logic.
    * Implements `IAsyncLock` and `IDisposable` interfaces.
    * Implements the Dispose pattern with both synchronous and asynchronous disposal methods.
    * Includes a finalizer to ensure proper disposal of unmanaged resources.
    * Throws `ObjectDisposedException` if the lock is used after disposal.
* **AsyncLockReleaser\<TLock> Struct:**
    * Implements `IAsyncDisposable` and releases the lock when disposed.
    * Ensures that the lock is released after it is acquired.
* **FifoLockQueueStrategy Class:**
    * Implements `IAsyncLockQueueStrategy` using a FIFO queue.
    * Provides a first-in, first-out mechanism for managing lock acquisition requests.
* **IAsyncLock Interface:**
    * Defines the contract for asynchronous locks.
    * Specifies the `AcquireAsync` and `ReleaseAsync` methods.
* **IAsyncLockQueueStrategy Interface:**
    * Defines a strategy for queuing asynchronous lock acquisition requests.
    * Allows for customizable queuing behavior (FIFO, LIFO, priority, etc.).

**Key Functionality:**

* **Asynchronous Acquisition:** The `AcquireInternalAsync` method allows asynchronous acquisition of the lock, with optional timeout and cancellation support.
* **Asynchronous Release:** The `ReleaseInternalAsync` method releases the lock asynchronously.
* **Customizable Queue Strategies:** The `AsyncLock` constructor accepts an optional `IAsyncLockQueueStrategy` to customize the order in which lock requests are processed.
* **Error Handling:** The classes handle timeout, cancellation, and disposal scenarios by throwing appropriate exceptions.
* **Disposal:** The `Dispose` and `DisposeAsync` methods release the resources used by the lock.
* **Events:** The `AsyncLockBase` provides events to notify when a lock changes state (acquired, released, timed out, cancelled).
* **Automatic Release:** The `AsyncLockReleaser<TLock>` struct ensures that the lock is automatically released when the releaser is disposed.
* **FIFO Queueing:** The `FifoLockQueueStrategy` class provides a FIFO queue for managing lock requests.

---

Future releases will be documented below.
