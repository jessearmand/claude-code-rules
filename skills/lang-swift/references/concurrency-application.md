# Task lifetime, cancellation and performance

## Match ownership to the operation

Use `async let` for a fixed number of independent results and a throwing task
group for dynamic fan-out. Bound outstanding work for large inputs. Return
values to the parent for aggregation and carry indices if order matters.
When abandoning a group early, cancel outstanding children. Scope exit still
waits for them to finish, so a timeout race cannot force uncooperative work
to stop.

`Task {}` inherits the surrounding actor context where applicable, priority
and task-local values. It is unstructured. Keep a handle when an owner needs
to await or cancel it. `Task.detached` drops inherited actor context and
task-local values. For CPU work inside a structured operation, consider the
[execution rules](concurrency-actors.md) before creating another task.

## Cancel the actual request

On Apple platforms, await `URLSession.data(for:)` directly so cancellation
reaches the underlying request. Creating a separate `dataTask` and cancelling
that handle leaves the awaited request running.

```swift
import Foundation

enum LoadError: Error {
    case invalidResponse
}

func loadData(_ request: URLRequest, session: URLSession) async throws -> Data {
    try Task.checkCancellation()
    let (data, response) = try await session.data(for: request)
    try Task.checkCancellation()
    guard let http = response as? HTTPURLResponse,
        (200..<300).contains(http.statusCode)
    else {
        throw LoadError.invalidResponse
    }
    return data
}
```

At the UI boundary, check cancellation and request identity before publishing
either success or failure. A cancelled request can throw `URLError.cancelled`.
Distinguish task cancellation from other transport failures. For SwiftUI,
consider [view-lifecycle work](../patterns.md).

When wrapping a callback API, use `withTaskCancellationHandler` to cancel the
same operation you started. The handler can run concurrently with registration
or before it. Synchronize registration, cancellation and completion, resume a
checked continuation exactly once, and call external callbacks outside locks.

## Measure before adding concurrency

Batch small computations, move independent CPU work out of UI isolation, and
minimize repeated actor hops. Poll cancellation between bounded chunks of CPU
work. For a cancellable five-minute delay use
`try await Task.sleep(for: .seconds(300))` where supported. Propagate cancellation
out of polling loops. For readiness checks wait for an observable condition
with a deadline.
