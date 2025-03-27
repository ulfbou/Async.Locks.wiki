```markdown
# Getting Started with Async.Locks

Welcome to the Getting Started guide for `Async.Locks`! This page will walk you through the installation process and introduce you to the library's basic usage.

## Installation

You can install `Async.Locks` using NuGet, which is the recommended approach for most .NET projects.

### Using NuGet Package Manager

1.  **Open your project in Visual Studio.**
2.  **Go to Tools > NuGet Package Manager > Manage NuGet Packages for Solution...**
3.  **Browse to the "Browse" tab.**
4.  **Search for "Async.Locks".**
5.  **Select the `Async.Locks` package and click "Install".**

### Using .NET CLI

1.  **Open a terminal or command prompt.**
2.  **Navigate to your project directory.**
3.  **Run the following command:**

    ```bash
    dotnet add package Async.Locks
    ```

### Cloning the Repository (For Development)

If you plan to contribute to or modify the library, you can clone the repository directly:

1.  **Open a terminal or command prompt.**
2.  **Navigate to the directory where you want to clone the repository.**
3.  **Run the following command:**

    ```bash
    git clone [https://github.com/yourusername/Async.Locks.git](https://www.google.com/search?q=https://github.com/yourusername/Async.Locks.git)
    ```

4.  **Open the solution file (`Async.Locks.sln`) in Visual Studio.**
5.  **Build the project.**

## Basic Usage

The `AsyncLock` class is the primary locking primitive in `Async.Locks`. It allows you to protect shared resources in asynchronous code. Here's a simple example:

```csharp
using Async.Locks;

public async Task BasicLockExampleAsync()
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

* We create an instance of `AsyncLock`.
* `AcquireAsync()` acquires the lock asynchronously.
* The `await using` statement ensures that the lock is automatically released when the critical section is finished.
* The code inside the `await using` block represents the critical section where you access the shared resource.

## Hello Async.Locks

Let's walk through a simple "Hello, Async.Locks!" example to demonstrate how to use the library in a real-world scenario. Imagine you have a shared counter that multiple asynchronous tasks need to increment:

```csharp
using Async.Locks;

public class SharedCounter
{
    private int counter = 0;
    private IAsyncLock counterLock = new AsyncLock();

    public async Task IncrementCounterAsync()
    {
        await using (await counterLock.AcquireAsync())
        {
            counter++;
            Console.WriteLine($"Counter incremented to: {counter}");
            await Task.Delay(100); // Simulate work
        }
    }

    public int GetCounter()
    {
        return counter;
    }
}

public async Task HelloAsyncLocksExampleAsync()
{
    var sharedCounter = new SharedCounter();
    var tasks = new List<Task>();

    for (int i = 0; i < 5; i++)
    {
        tasks.Add(sharedCounter.IncrementCounterAsync());
    }

    await Task.WhenAll(tasks);

    Console.WriteLine($"Final counter value: {sharedCounter.GetCounter()}");
}
```

**Explanation:**

* We create a `SharedCounter` class that encapsulates the shared counter and the lock.
* The `IncrementCounterAsync()` method increments the counter inside a critical section protected by `counterLock`.
* We create multiple tasks that call `IncrementCounterAsync()` concurrently.
* `Task.WhenAll()` ensures that all tasks complete before we print the final counter value.
* Without the lock, the counter value would be unpredictable due to race conditions.

This example demonstrates how `AsyncLock` can be used to protect shared resources in asynchronous scenarios. For more advanced usage, please refer to the [Usage](Usage) and [Advanced Usage](Advanced-Usage) pages.
```
