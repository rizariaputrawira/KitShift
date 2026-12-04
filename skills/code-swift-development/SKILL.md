---
name: code-swift-development
description: "[Emil Kowalski] Write, review, or migrate Swift; diagnose concurrency errors, hangs, data races, retain cycles, or performance problems. Also use when explicitly requested as write-swift."
---

Modified adaptation; public metadata/routing and Swift guidance updated locally. See [SOURCES.md](SOURCES.md)
and the complete [MIT notice](LICENSE.emil).

# Write Swift

## Task and toolchain

Handle the current Swift request directly. Loading this skill does not require a greeting or an additional question before proceeding. If no actionable request is supplied, ask what Swift task the user wants help with.

Before choosing syntax or concurrency behavior, inspect the actual compiler (`swift --version` when available), active language mode, package tools version, target platforms/SDKs, deployment targets, and relevant feature flags and actor-isolation settings. Report unavailable evidence rather than assuming a toolchain.

Version labels in the references are retained upstream reference labels, not a current release inventory or a guarantee that every example compiles. Verify the features and APIs needed for the requested change against its actual toolchain and deployment constraints; retain a supported alternative when necessary. Proposal acceptance or implementation on a development branch does not establish availability in the project's compiler or SDK. Loading this skill does not authorize installing a toolchain, migrating a project, or changing build settings.

The through-line: **Swift is a progressive-disclosure language. Start with the simplest, most static, most single-threaded thing that works, and buy dynamism — concurrency, reference semantics, existentials, unsafe pointers — only where you can point at the reason.** Every rule in the references is an application of that.

Model this hierarchy of defaults. Move down a level only with a reason you can state:

| Need         | Reach for               | Move down only when                                        |
| ------------ | ----------------------- | ---------------------------------------------------------- |
| Data         | `struct` / `enum`       | you need identity, sharing, or inheritance                 |
| Abstraction  | concrete type           | you have repeated code across types                        |
| Polymorphism | `some P` (generic)      | you need heterogeneous storage → `any P`                   |
| Execution    | main actor, synchronous | profiling shows a hang → `async` → `@concurrent` → `actor` |
| Memory       | `Array`, `String`       | profiling shows the cost → `InlineArray`, `Span`           |
| Safety       | safe API                | C interop or a measured hot path → `Unsafe*`               |

## References

- For modeling, errors, APIs or syntax, read [language and API](references/language-and-api.md).
- For isolation, task lifetime, SwiftUI or Swift 6 migration, read [concurrency and migration](references/concurrency-and-migration.md).
- For performance, object lifetime, tests, logging or unsafe interop, read [testing and diagnostics](references/testing-and-diagnostics.md).
- For an idiom lookup, read the [quick reference](references/quick-reference.md).

Verify affected code with the project's observed toolchain, or state what evidence is unavailable.
