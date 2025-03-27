# API Reference

This page provides detailed API documentation for the `Async.Locks` library, serving as a comprehensive resource for developers looking to understand and utilize its various components.

## Interfaces

* **[IAsyncLock](API-Reference-IAsyncLock):** Represents an asynchronous lock that can be used to synchronize access to a resource.
* **[IAsyncLockQueueStrategy](API-Reference-IAsyncLockQueueStrategy):** Defines a strategy for queuing asynchronous lock acquisition requests. Specialized implementations can change the queuing behavior (FIFO, LIFO, priority, etc.).

## Classes

* **[AsyncLockBase](API-Reference-AsyncLockBase):** A base class for implementing specialized asynchronous locks.
* **[AsyncLock](API-Reference-AsyncLock):** Represents an asynchronous lock that can be used to synchronize access to a resource.
* **[AsyncLockReleaser<TLock>](API-Reference-AsyncLockReleaser):** Represents a releaser that releases the lock when disposed.
* **[FifoLockQueueStrategy](API-Reference-FifoLockQueueStrategy):** A basic FIFO implementation of `IAsyncLockQueueStrategy`.

This API reference provides a detailed overview of the core components of the `Async.Locks` library. For further examples and usage scenarios, please refer to the [Usage](Usage) and [Advanced Usage](Advanced-Usage) pages.
