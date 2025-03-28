# IAsyncLockQueueStrategy API Reference

## Overview

The `IAsyncLockQueueStrategy` interface defines a strategy for queuing asynchronous lock acquisition requests. Specialized implementations can change the queuing behavior (FIFO, LIFO, priority, etc.).

## Namespace

```csharp
using Async.Locks;
```

## Interface Definition

```csharp
public interface IAsyncLockQueueStrategy
```

## Methods

### `void Enqueue(TaskCompletionSource<IAsyncDisposable> tcs)`

- **Description:** Enqueues a task completion source representing a lock acquisition request.
- **Parameters:**
  - `tcs`: The task completion source to enqueue.

### `bool TryDequeue(out TaskCompletionSource<IAsyncDisposable>? tcs)`

- **Description:** Attempts to dequeue a task completion source representing a lock acquisition request.
- **Parameters:**
  - `tcs`: When this method returns, contains the dequeued task completion source if the operation succeeded, or null if it failed.
- **Returns:** `true` if a task completion source was successfully dequeued; otherwise, `false`.

## Simple LIFO Implementation Example

To implement the `IAsyncLockQueueStrategy` interface following the Last-In-First-Out (LIFO) strategy, you can use a `Stack` to manage the task completion sources. Below is the implementation:

### LifoLockQueueStrategy Class

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;

namespace Async.Locks
{
    public class LifoLockQueueStrategy : IAsyncLockQueueStrategy
    {
        private readonly Stack<TaskCompletionSource<IAsyncDisposable>> _stack;

        public LifoLockQueueStrategy()
        {
            _stack = new Stack<TaskCompletionSource<IAsyncDisposable>>();
        }

        public void Enqueue(TaskCompletionSource<IAsyncDisposable> tcs)
        {
            lock (_stack)
            {
                _stack.Push(tcs);
            }
        }

        public bool TryDequeue(out TaskCompletionSource<IAsyncDisposable>? tcs)
        {
            lock (_stack)
            {
                if (_stack.Count > 0)
                {
                    tcs = _stack.Pop();
                    return true;
                }
                tcs = null;
                return false;
            }
        }
    }
}
```

### Usage Example with LIFO Strategy

```csharp
// Create an instance of LifoLockQueueStrategy
var lifoQueueStrategy = new LifoLockQueueStrategy();

// Create an AsyncLock with the LIFO queue strategy
var asyncLock = new AsyncLock(lifoQueueStrategy);

// Acquire the lock asynchronously using the LIFO strategy
await using (await asyncLock.AcquireAsync())
{
    // Perform operations while holding the lock
}

// The lock is automatically released when exiting the using block
```

In this example, `LifoLockQueueStrategy` implements the `IAsyncLockQueueStrategy` interface, using a stack to manage lock acquisition requests in a LIFO order.