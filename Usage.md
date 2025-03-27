# Usage

This page provides a comprehensive guide to using the `Async.Locks` library, focusing on practical examples and best practices.

## Introduction to Usage

The `Async.Locks` library offers asynchronous locking primitives, primarily `AsyncLock`, to manage concurrent access to shared resources in asynchronous .NET applications. These primitives are crucial for preventing race conditions and ensuring thread safety in scenarios where multiple tasks or threads need to access the same resource.

## Basic Usage

The `AsyncLock` class provides a simple way to protect shared resources in asynchronous code. Here's a basic example:

```csharp
using Async.Locks;

public async Task ExampleAsync()
{
    IAsyncLock asyncLock = new AsyncLock();

    await using (await asyncLock.AcquireAsync())
    {
        // Critical section: Access shared resource here.
        Console.WriteLine("Lock acquired, accessing shared resource.");
        await Task.Delay(500); // Simulate work
        Console.WriteLine("Shared resource access complete.");
    }

    Console.WriteLine("Lock released.");
}
```

**Explanation:**

* `AsyncLock` is instantiated to create a new lock.
* `AcquireAsync()` acquires the lock asynchronously.
* The `await using` statement ensures that the lock is automatically released when the critical section is finished.
* Inside the `await using` block, you can safely access the shared resource.

**Best Practices:**

* Always use `await using` to ensure the lock is released, even if exceptions occur.
* Keep the critical section as short as possible to minimize contention.

## Advanced Usage

### Handling Task Cancellation

```csharp
using Async.Locks;
using System.Threading;

public async Task ExampleWithCancellationAsync(CancellationToken cancellationToken)
{
    IAsyncLock asyncLock = new AsyncLock();

    try
    {
        await using (await asyncLock.AcquireAsync(cancellationToken: cancellationToken))
        {
            Console.WriteLine("Lock acquired, accessing resource.");
            await Task.Delay(1000, cancellationToken); // Simulate work
            Console.WriteLine("Resource access complete.");
        }
        Console.WriteLine("Lock released.");
    }
    catch (TaskCanceledException)
    {
        Console.WriteLine("Operation cancelled.");
    }
}
```

### Handling Timeouts

```csharp
using Async.Locks;
using System;

public async Task ExampleWithTimeoutAsync()
{
    IAsyncLock asyncLock = new AsyncLock();
    var timeout = TimeSpan.FromMilliseconds(200);

    try
    {
        await using (await asyncLock.AcquireAsync(timeout: timeout))
        {
            Console.WriteLine("Lock acquired, accessing resource.");
            await Task.Delay(100); // Simulate work
            Console.WriteLine("Resource access complete.");
        }
        Console.WriteLine("Lock released.");
    }
    catch (TimeoutException)
    {
        Console.WriteLine("Lock acquisition timed out.");
    }
}
```

### Custom Queue Strategies

```csharp
using Async.Locks;

public async Task ExampleWithLifoQueueAsync()
{
    IAsyncLock asyncLock = new AsyncLock(new LifoLockQueueStrategy());

    await using (await asyncLock.AcquireAsync())
    {
        Console.WriteLine("Lock acquired with LIFO queue.");
        await Task.Delay(100);
    }
    Console.WriteLine("Lock released.");
}
```

## Best Practices

* **Minimize Critical Sections:** Keep the code inside the lock as short as possible to reduce contention.
* **Use Timeouts and Cancellation:** Implement timeouts and cancellation to prevent deadlocks and improve responsiveness.
* **Error Handling:** Properly handle exceptions that might occur inside the critical section.
* **Avoid Nested Locks:** If possible, avoid nested locks to prevent potential deadlocks.
* **Use Custom Queue Strategies when needed:** Tailor the lock behavior to your specific needs.
* **Use Events:** Subscribe to the events in order to monitor the lock.

## Common Pitfalls

* **Forgetting to Release the Lock:** Always use `await using` to ensure the lock is released.
* **Deadlocks:** Be careful when using nested locks or when tasks are waiting on each other.
* **Race Conditions:** Ensure all shared resources are properly protected by locks.
* **Incorrect Cancellation/Timeout Handling:** Make sure to handle `TaskCanceledException` and `TimeoutException` appropriately.

## Code Snippets

### Protecting a Shared Resource

```csharp
private static int sharedResource = 0;
private static IAsyncLock resourceLock = new AsyncLock();

public static async Task AccessSharedResourceAsync()
{
    await using (await resourceLock.AcquireAsync())
    {
        sharedResource++;
        Console.WriteLine($"Shared resource incremented: {sharedResource}");
        await Task.Delay(100); // Simulate work
    }
}
```

### Handling Contention

```csharp
public static async Task HandleContentionAsync(CancellationToken cancellationToken)
{
    IAsyncLock contentionLock = new AsyncLock();

    try
    {
        await using (await contentionLock.AcquireAsync(cancellationToken: cancellationToken))
        {
            Console.WriteLine("Contention lock acquired.");
            await Task.Delay(1000, cancellationToken);
            Console.WriteLine("Contention lock released.");
        }
    }
    catch (TaskCanceledException)
    {
        Console.WriteLine("Contention handling cancelled.");
    }
}
```
