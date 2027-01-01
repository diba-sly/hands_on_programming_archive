# Synchronization in .NET

Synchronization primitives coordinate access to shared state. Choose one based on the scope, ownership rules, and whether the code needs to wait asynchronously. A thread lock is not automatically an inter-process lock.

## Common primitives

| Primitive | Typical scope and behavior |
| --- | --- |
| `lock` / `Monitor` | Mutual exclusion among threads in one process. A monitor is thread-affine: the thread that enters it must exit it. Do not `await` inside a C# `lock`. |
| `Mutex` | Mutual exclusion that can coordinate across processes when a named system mutex is used. It is thread-affine and generally more expensive than in-process primitives. |
| `Semaphore` | Limits concurrent entrants and can be named for inter-process coordination. It is not owned by the thread that acquired it. |
| `SemaphoreSlim` | Lightweight, process-local concurrency limit. Supports asynchronous waiting with `WaitAsync`; it is not thread-affine. |
| `ReaderWriterLockSlim` | Allows concurrent readers or one writer in synchronous, in-process code. Its ownership is thread-affine; do not hold it across `await`. |
| `SpinLock` | Spins while waiting instead of blocking. Use only for very short critical sections when measurement justifies it; spinning can waste CPU. |

`lock`/`Monitor` and mutexes provide exclusive access. Semaphores are counters that limit concurrent access; a semaphore with a maximum count of one can be used for mutual exclusion, but it does not have the same ownership behavior as a mutex. These primitives are not interchangeable.

## Asynchronous waiting with `SemaphoreSlim`

Always release a successfully acquired semaphore in a `finally` block. `WaitAsync` returns `false` if its timeout expires before acquisition:

```csharp
if (!await semaphore.WaitAsync(timeout, cancellationToken))
{
    throw new TimeoutException("The operation could not acquire the semaphore in time.");
}

try
{
    await ProcessAsync(cancellationToken);
}
finally
{
    semaphore.Release();
}
```

The `SemaphoreSlim` instance must have been initialized with an appropriate initial and maximum count. `Release` is not restricted to the thread that called `WaitAsync`, so the calling code must still enforce correct acquire/release pairing.

## Per-entity coordination

A `ConcurrentDictionary<TKey, SemaphoreSlim>` is one possible building block for per-key coordination. A production implementation must also handle cancellation, guaranteed release, dictionary-entry lifetime, and races while removing unused semaphores. The short illustrative pattern below deliberately does not implement those lifecycle concerns:

```csharp
var gate = locks.GetOrAdd(entityId, _ => new SemaphoreSlim(1, 1));
await gate.WaitAsync(cancellationToken);
try
{
    await ProcessEntityAsync(entityId, cancellationToken);
}
finally
{
    gate.Release();
}
```

Use a maintained keyed-lock implementation or add carefully tested lifetime management before adopting this pattern in production.

## References

- *C# in a Nutshell*, sections on exclusive and reader-writer locking
- [Semaphore and SemaphoreSlim](https://learn.microsoft.com/dotnet/standard/threading/semaphore-and-semaphoreslim)
- [`SemaphoreSlim.WaitAsync`](https://learn.microsoft.com/dotnet/api/system.threading.semaphoreslim.waitasync)
- [Locking in C#](https://code-maze.com/csharp-locking-mechanism/)
