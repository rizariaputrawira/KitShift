# Concurrency and migration

## 3. Concurrency: stay single-threaded until profiling says otherwise

Swift 6.2 introduced opt-in changes to nonisolated async execution. Compiler version alone does not establish the active behavior.

Start every app entirely on the main thread. Single-threaded code goes a long way, and most apps never need to leave it.

**The progression, in order. Do not skip steps.**

1. **Single-threaded on the main actor.** No concurrency at all. Fine for most apps.
2. **`async`/`await`** to hide latency (network, disk). Still no concurrency of your own — SDK APIs like `URLSession.data(from:)` offload on your behalf.
3. **`@concurrent`** to move _your_ expensive work off the main thread — only after Instruments shows a hang.
4. **`actor`** to move _state_ off the main actor — only when too much main-actor state is forcing tasks to hop back constantly.

**Inspect build settings before recommending changes.** Within an authorized migration or configuration change, evaluate **Approachable Concurrency** and, separately, **Default Actor Isolation** for each target. `MainActor` defaults can suit app/UI modules; general-purpose libraries need an isolation contract appropriate to their clients. If supported by the package toolchain, `swiftSettings: [.defaultIsolation(MainActor.self)]` selects a main-actor default. Do not enable these settings automatically, assume an Xcode template's defaults apply to an existing target, or conflate default actor isolation with nonisolated async execution.

### The rule that changed

**Distinguish actor-isolated functions from nonisolated async functions.** Actor-isolated functions execute on their specified actor. For nonisolated async functions, [SE-0461](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0461-async-function-isolation.md) gates caller-actor inheritance behind `NonisolatedNonsendingByDefault`; Swift 6.2 alone does not turn it on.

- **`@concurrent`** on an async function explicitly selects execution off the caller's actor on the generic executor. Use it for CPU-heavy work when supported; it is not a promise of a particular OS thread.
- **`nonisolated(nonsending)`** explicitly selects caller-actor execution when supported. With `NonisolatedNonsendingByDefault` enabled, this is also the default for nonisolated async functions; without it, their default is generic-executor execution.
- **Plain `nonisolated`** removes actor isolation from a declaration but does not by itself guarantee caller-actor execution for an async function. Without explicit annotations, inspect inferred isolation and active defaults rather than assuming where the function runs.

```swift
nonisolated struct PhotoProcessor {          // decoupled from the main actor
  @concurrent                                // executes off the caller's actor
  func process(_ data: Data) async -> ProcessedPhoto {
    async let sticker = extractSticker(data)  // two independent jobs, in parallel
    async let colors  = extractColors(data)
    return await ProcessedPhoto(sticker: sticker, colors: colors)
  }
}
```

- **Profile before you offload.** Use Instruments (Time Profiler, hangs). If the code can be made faster without concurrency, always do that first. Concurrency has real cost — task allocation, scheduling, and reasoning.
- **Don't spawn a task for trivial work.** A child task to read a `UserDefaults` value costs more than it saves.
- **One task per end-to-end operation.** Work that must happen in order goes in _one_ task; independent operations get separate tasks so the runtime can interleave them.
- **`await` is a suspension point, and it breaks atomicity.** State can change while you're suspended, and you may resume on a different thread. Re-check assumptions after every `await`. Never hold a lock across one. Never rely on thread-local storage across one.

### Actor reentrancy

Actors guarantee mutual exclusion, not transactions. Between two `await`s on the same actor, other work runs.

- **Mutate actor state in synchronous methods.** Synchronous code on an actor runs to completion uninterrupted — that's your transaction boundary.
- **Keep async actor methods thin**, composed of synchronous transactional operations, and leave the actor in a consistent state at every `await`.
- The classic bug: check cache → `await` download → write cache. Two tasks both miss, both download, the second clobbers the first. Re-check after the `await`, or dedupe the in-flight work.
- **Actors do not guarantee FIFO or strict priority order.** Executors can consider priority when selecting jobs. When operations must remain ordered across suspension points, await them sequentially in one task, or use an explicitly ordered producer and a single consumer; an actor or `AsyncStream` alone does not establish ordering among concurrent producers.


## 4. Sendable and sharing data

`Sendable` marks a type safe to share across isolation domains. The compiler checks it at every task and actor boundary.

- **Structs and enums can be `Sendable` when their storage is.** Inference covers eligible non-public types not exposed with `@usableFromInline`, and frozen public structs/enums; public non-frozen types require an explicit conformance. Treat an exported `Sendable` conformance as an API promise.
- **Actors and `@MainActor` classes are implicitly `Sendable`**, because their state is isolated.
- **Choose model isolation from its owner and sharing needs.** A model confined to one domain can remain non-`Sendable`; a UI-owned model may appropriately be `@MainActor`. `nonisolated` removes actor isolation but does not make shared mutation safe or by itself permit transferring a non-`Sendable` instance.
- **You can still _send_ a non-`Sendable` object between domains** as long as the sender stops using it. Make all your mutations _before_ handing it off; touching it afterward is the error.
- Closures capture state too. Only mark a function type `@Sendable` if it genuinely crosses domains.
- **`@unchecked Sendable` is a promise the compiler can't check.** Reserve it for types with real internal synchronization (a `Mutex`, a lock). Same for `nonisolated(unsafe)` on a global — last resort, not a warning silencer.

**When you hit a data-race error, work down this list:**

1. **Don't share it.** Move the shared object into a local so each concurrent job gets its own instance. (This is the fix for the overwhelming majority of real errors.)
2. **Make it a `Sendable` value type**, so "sharing" is really copying.
3. **Isolate it to an actor** — the main actor, or your own.
4. Only then reach for `Mutex`/`Atomic` from the `Synchronization` module (store them in `let` properties), or `@unchecked Sendable`.

**Global and static variables are the most common source of errors.** In order of preference: make it a `let`; put it on `@MainActor`; wrap it in a `Mutex`; `nonisolated(unsafe)`. Note globals in Swift are initialized lazily _and_ atomically — unlike C.

**Bridging old callback APIs:** choose isolation from the callback's documented execution contract. Annotate owned delegate protocols with `@MainActor` only when that contract is appropriate. Use `MainActor.assumeIsolated { }` only when execution on the main actor is already guaranteed; it checks that assumption and can trap, rather than hopping to the actor. If the callback may run elsewhere, explicitly hop to the actor and respect sendability, ownership, ordering, and any synchronous-return requirements. `@preconcurrency` can defer isolation checking but does not establish correct execution or make an arbitrary callback safe. Use `@preconcurrency import` only as a bounded migration aid for a dependency whose annotations are not yet suitable, not as proof of safety.


## 5. Structured concurrency

Always prefer structured tasks.

Structured tasks (`async let`, task groups) cannot outlive their scope; the scope waits for their completion, and cancellation, priority, and task-local values propagate through the task tree. `Task { }` is unstructured but does inherit available priority, task-local values, and actor context. Unlike a child task, it has no automatic parent lifetime or cancellation relationship. `Task.detached` does not inherit that context.

- **`async let`** for a fixed, statically known number of concurrent children.
- **`withTaskGroup`** when the number is dynamic. Task groups conform to `AsyncSequence` — iterate results as they land. Use **`withDiscardingTaskGroup`** for nonthrowing children whose results are unused; completed children are cleaned up without retaining their results. Use **`withThrowingDiscardingTaskGroup`** for throwing children whose results are unused: a child failure automatically cancels the group and its siblings and is propagated out of the group. Cancellation remains cooperative, and the scope awaits its children before returning. See [SE-0381](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0381-task-group-discard-results.md).
- **`Task { }`** only when the work's lifetime doesn't fit a scope — reacting to a delegate callback, a button tap, a view appearing. It inherits actor isolation and priority; you must manage cancellation yourself.
- **`Task.detached`** almost never. It inherits nothing — not isolation, not priority, not task-locals. If you need a detached root, put a task group _inside_ it rather than detaching repeatedly.

**Cancellation is cooperative.** Cancelling records cancellation; work must respond to it. Check `Task.isCancelled` or `try Task.checkCancellation()` before expensive work and at useful boundaries in synchronous helpers. Reuse cancellation-aware async APIs where available. When bridging a suspended operation that otherwise cannot react, use `withTaskCancellationHandler` to cancel or unblock its underlying source. The handler can run immediately and concurrently with the operation, including before an already-cancelled operation starts; synchronize shared bridge state and ensure any continuation resumes exactly once.

**Bound your concurrency.** Don't fan out one child per item over an unbounded list. Start N children, then add a new one each time one finishes.

**Task-local values** (`@TaskLocal`) propagate context — a request ID, a trace span — down the task tree without threading a parameter through every signature. Make them optional so unbound reads have a sensible default.

**Bridging callbacks:** `withCheckedContinuation` / `withCheckedThrowingContinuation`. The contract is **resume exactly once on every path** — never resuming hangs the caller forever; resuming twice is a fatal error. For delegate APIs that fire later, store the continuation and nil it out when you resume. Verify compiler and API availability before choosing any newer continuation type; do not assume a proposal or version label establishes support.

**`AsyncSequence`:** iterate with `for await` / `for try await`. Adapt an existing handler- or delegate-based API with `AsyncStream` / `AsyncThrowingStream` — construct the source inside the closure, `yield` from the handler, and clean up in `onTermination`.


## 6. Concurrency in SwiftUI

- **Inspect the SDK's actual `View` isolation annotations and the project's defaults.** Modern SwiftUI SDKs isolate `View` to `@MainActor`, but older SDKs differed and declarations can explicitly be nonisolated. `@State` alone does not establish an arbitrary callback's execution contract. Remove redundant annotations only when the retained contract is equivalent for supported clients and toolchains.
- **Some SwiftUI APIs permit work outside the main actor.** Inspect each callback or protocol requirement's actual isolation and `@Sendable` signature; `@Sendable` constrains transferable captures, not a guaranteed thread or executor. Where a closure cannot access actor-isolated `self`, capture the needed safe value instead of the whole view.

```swift
.visualEffect { [pulse] effect, proxy in    // copy the Bool, don't capture self
  effect.blur(radius: pulse ? 2 : 0)
}
```

- **SwiftUI's action callbacks are synchronous on purpose.** Time-sensitive UI updates — starting an animation in response to a gesture or a scroll event — must happen on the same frame as the event. Put the `withAnimation` state change in the synchronous callback; open a `Task` only for the long-running work that follows.
- **Put a piece of state on the seam between UI and async work.** The view kicks off a task; the async layer does a synchronous mutation when it finishes; the UI reacts. That keeps view logic synchronous and makes the async logic testable without importing SwiftUI.


## 16. Migrating an existing codebase to Swift 6

The order matters, and mixing steps is how migrations stall.

1. **Build with the new compiler first.** Source compatibility means this should just work, in Swift 5 mode.
2. **Per target, enable complete concurrency checking** (Swift 5 mode + all Swift 6 warnings). Start with the **UI/app layer**, not the frameworks below it — much of it is already main-actor-annotated by the SDK, so the fix rate is high.
3. **Fix the warnings, cheapest first.** Expect hundreds of warnings from a handful of root causes: `var` globals that should be `let`, free functions that belong on `@MainActor`, one public struct that needs `: Sendable`. A single line can clear dozens.
4. **Flip the target to the Swift 6 language mode** to lock the work in.
5. **Move to the next target and repeat.**
6. **Refactor afterwards, separately.** Never combine a significant refactor with enabling data-race safety — you'll have to back out both.

Within an authorized migration, evaluate **Approachable Concurrency** and default actor isolation per target instead of requiring either setting before work can begin. Preserve the project's agreed checking and compatibility requirements; confirm available migration tooling against the actual Xcode/toolchain rather than assuming it will apply every change automatically.

