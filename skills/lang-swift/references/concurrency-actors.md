# Actor isolation and execution

## Where does this work run?

Separate two decisions when reviewing Swift 6.2+ code. Approachable Concurrency
can enable several features together. Check each target's effective settings.

- **Declaration isolation.** With MainActor default isolation, eligible
  unannotated declarations infer `@MainActor`. SwiftPM tools 6.2+ expose
  `.defaultIsolation(MainActor.self)`. Check explicit annotations, superclass
  and protocol requirements before inferring isolation from the module.
- **Execution of nonisolated async functions.** Under legacy rules these switch
  to the generic executor. With `NonisolatedNonsendingByDefault` enabled, they
  run on the caller's actor when there is one. Check the callee's module.
  This flag alone does not make a declaration main-actor isolated.

For Swift 6.2+ with nonisolated module defaults, the following functions make
the intended behavior explicit regardless of that feature flag.

```swift
nonisolated(nonsending) func readValue(_ read: () -> Int) async -> Int {
    read()
}

@concurrent
func sortedValues(_ values: [Int]) async throws -> [Int] {
    try Task.checkCancellation()
    return values.sorted()
}

@MainActor
final class Results {
    private var values: [Int] = []

    func sortedSnapshot() async throws -> [Int] {
        let count = await readValue { self.values.count }
        guard count > 0 else { return [] }
        return try await sortedValues(values)
    }
}
```

`@concurrent` switches to the concurrent executor, with no guarantee of a
particular thread. The caller still awaits the result. Use it for measured CPU
work where leaving the actor matters. A suspending network request alone
rarely needs it. Preserve existing isolation contracts on older toolchains.

## Actor invariants

An actor serializes isolated segments. Other tasks can change its state at a
suspension point. Keep related checks and mutations in one synchronous isolated
method, or revalidate a generation, identity or precondition after awaiting.

Use `@MainActor` for UI-owned state. For a short synchronous update from another
domain, `await MainActor.run` lets the caller observe completion. An unstructured
`Task { @MainActor in ... }` has its own lifetime. A custom global actor can
coordinate several types sharing one domain. Prefer an instance actor when
each instance should progress independently.

For an API that needs the caller's isolation explicitly, consider an
`isolated (any Actor)? = #isolation` parameter. For callbacks that preserve
their own dynamic isolation, inspect `@isolated(any)`. Neither implies that
a captured mutable reference can be freely shared.
