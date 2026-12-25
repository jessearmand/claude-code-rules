# Diagnose and test concurrency

## Trace the first failing boundary

Read the diagnostic notes on both the original access and the later use.
Reproduce under the [target's actual settings](concurrency-quickstart.md).

| Symptom | What to inspect |
|---|---|
| Sending a value risks data races | Find aliases and subsequent reads. Transfer ownership or send a snapshot. |
| Mutation of a captured variable | Return results to the parent or serialize mutation in the owner. |
| Actor-isolated member in a synchronous context | Check the caller's isolation and protocol requirements. Move the operation to its owner or await a hop from async code. |
| UI stalls despite `await` | Profile synchronous work before and after suspension. Inspect inherited actor context and the callee's isolation settings. |
| An old result replaces newer state | Force out-of-order completion and recheck request identity after suspension. |

Use actor assertions where an isolation invariant matters. `Thread.current`
is unavailable from async contexts in Swift 6 mode. Thread identity also
cannot establish actor isolation.

```swift
@MainActor
func verifyUIIsolation() async {
    MainActor.assertIsolated()
    await Task.yield()
    MainActor.assertIsolated()
}
```

`Task.yield()` does not guarantee a context switch or a particular interleaving.
Use the Swift Concurrency instrument for task lifetimes and actor contention,
and Time Profiler for long synchronous work.

## Make the failure observable

- For reentrancy, suspend a fake dependency at a controlled point, update
  actor state, release the dependency and verify the final state.
- For cancellation, wait until the operation registers, cancel its owner,
  and assert that the actual operation stops and no stale result is published.
  Also exercise cancellation before registration and racing with completion.
- For shared mutation, await all workers before asserting the invariant.
  In XCTest, await actor reads into locals before passing them to synchronous
  assertion autoclosures.
- For legacy code or unchecked conformances, run `swift test --sanitize thread`
  on a supported SwiftPM host, or enable Thread Sanitizer in the Xcode test
  scheme on a supported destination. A clean run only covers executed paths.
  Test logical ordering and cancellation separately.
