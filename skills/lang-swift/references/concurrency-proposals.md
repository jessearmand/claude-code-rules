# Swift concurrency proposal guide

Use the implementation version to locate the compiler feature. Check
[the target settings](concurrency-quickstart.md) for actual defaults, language
mode, SDK and deployment availability. Follow the proposal for its detailed
rules and [Swift Evolution](https://www.swift.org/swift-evolution/) for updates.

| Implemented | Proposal | When to consult it |
|---|---|---|
| 5.10 | [SE-0411](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0411-isolated-default-values.md) | Isolation of default expressions and evaluation at call sites |
| 6.0 | [SE-0414](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0414-region-based-isolation.md) | Whether aliases prevent moving a non-Sendable value between regions |
| 6.0 | [SE-0420](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0420-inheritance-of-actor-isolation.md) | Inheriting caller isolation with `#isolation` and isolated parameters |
| 6.0 | [SE-0430](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0430-transferring-parameters-and-results.md) | `sending` parameter and result contracts |
| 6.0 | [SE-0431](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0431-isolated-any-functions.md) | Function values that carry dynamic actor isolation |
| 6.0 | [SE-0433](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0433-mutex.md) | Synchronous mutual exclusion using `Synchronization.Mutex` |
| 6.2 | [SE-0461](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0461-async-function-isolation.md) | `nonisolated(nonsending)`, `@concurrent` and `NonisolatedNonsendingByDefault` |
| 6.2 | [SE-0466](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0466-control-default-actor-isolation.md) | MainActor default isolation for eligible declarations |

For foundational concepts see the [Swift language guide](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/).
