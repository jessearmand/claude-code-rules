# Inspect the target before changing concurrency

## Establish the build settings

1. Check the repository's toolchain pin, CI matrix and wrapper scripts. Run
   `swift --version` in the build environment. On macOS compare `xcode-select -p`,
   `xcodebuild -version` and `xcrun swift --version` if the IDE and shell disagree.
2. For SwiftPM inspect the selected `Package.swift` and `swift package dump-package`.
   The tools version gates manifest APIs and supplies defaults. Check package
   language versions or modes, target `swiftSettings`, conditional flags and
   plugins. A 5.10 manifest can build in Swift 5 mode under a Swift 6 compiler.
   The per-target `.swiftLanguageMode(.v6)` setting requires tools 6.0+.
3. For Xcode use `xcodebuild -showBuildSettings` with the actual project or
   workspace, scheme, configuration and destination. Inspect `SWIFT_VERSION`,
   `SWIFT_STRICT_CONCURRENCY`, `SWIFT_DEFAULT_ACTOR_ISOLATION`,
   `SWIFT_APPROACHABLE_CONCURRENCY`, upcoming feature settings and `OTHER_SWIFT_FLAGS`.
   App, framework and test targets can differ.
4. Resolve ambiguity from the target's compiler invocation in the build log.
   Look for `-swift-version`, `-strict-concurrency`, `-default-isolation`,
   `-enable-upcoming-feature`, `-sdk` and `-target`. Check the minimum OS and
   platform availability separately from compiler support.

## Stage a migration

In Swift 5 language mode, use complete checking to surface migration warnings.
For a SwiftPM package that supports a direct build, try
`swift build -Xswiftc -strict-concurrency=complete`. In Xcode set Strict
Concurrency Checking to Complete for the target under investigation.
Swift 6 language mode already enforces complete checking.

Group diagnostics by the owner of the shared state. Fix that boundary first,
then recheck callers, callbacks and tests. Migrate one target at a time when
requested. Keep changes to language mode, deployment targets, default isolation
and unrelated upcoming features separate.

See [Swift's migration guide](https://www.swift.org/migration/documentation/swift-6-concurrency-migration-guide/enabledataracesafety/)
and [actor execution rules](concurrency-actors.md).
