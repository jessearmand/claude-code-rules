# Sharing and transferring values

Start with the accesses on both sides of the boundary. Identify who can still
mutate the value, including through aliases and closure captures.

- **Shared values.** Actors are Sendable. Eligible internal structs and enums
  can infer Sendable when their stored values are Sendable. Declare public
  conformances deliberately. A regular final class can explicitly conform
  with immutable Sendable storage. A `let` reference alone does not freeze
  the referenced object.
- **One-way transfer.** Region-based isolation can prove a disconnected value
  safe to transfer. A `sending` parameter or result expresses that requirement
  at an API boundary. Reusing an alias in the source domain can invalidate
  the transfer. Copy a snapshot if the sender still needs access.
- **Closures.** Inspect the signature for `@Sendable`, actor isolation and
  transfer requirements. Capture immutable snapshots or an actor reference.
  A capture list copies a reference to a class instance, leaving its mutable
  state shared.
- **Shared mutable state.** Put state behind an actor or an existing lock.
  Protect compound operations together. Never suspend while holding a mutex.
  `Synchronization.Mutex` requires macOS 15 or iOS 18 on those platforms.
  Check availability before proposing it to a back-deployed target.

```swift
struct Snapshot<Value> {
    let value: Value
}

extension Snapshot: Sendable where Value: Sendable {}

actor Inventory {
    private var remaining = 10

    func reserve(_ count: Int) -> Snapshot<Int>? {
        guard count > 0, count <= remaining else { return nil }
        remaining -= count
        return Snapshot(value: remaining)
    }
}
```

For delegate callbacks, verify the delivery contract. Extract Sendable data
before crossing to the owner. Use `MainActor.assumeIsolated` only when the
executor is already guaranteed and a failed runtime check is appropriate.

For legacy interop, document the synchronization invariant and audit every
access before using `@unchecked Sendable` or `nonisolated(unsafe)`.
`@preconcurrency import` can defer diagnostics for an imported module.
It supplies no synchronization. Track when to remove the workaround.
