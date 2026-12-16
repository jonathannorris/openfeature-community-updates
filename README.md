# OpenFeature Community Updates

A biweekly digest of the most notable pull requests, issues, and discussions across the [open-feature](https://github.com/open-feature) org. Each edition curates what actually shipped and what's worth watching, skipping routine dependency bumps and automated release PRs.

> These digests are generated automatically by an AI agent on a recurring schedule. They aim to surface signal, but may miss or misframe things; corrections and PRs welcome.

## Recent editions

<!-- BEGIN:editions -->
- [Dec 2 to Dec 16, 2026](./updates/2026-12-16.md)
- [Nov 25 to Dec 9, 2026](./updates/2026-12-09.md)
- [Nov 18 to Dec 2, 2026](./updates/2026-12-02.md)
- [Nov 11 to Nov 25, 2026](./updates/2026-11-25.md)
- [Nov 4 to Nov 18, 2026](./updates/2026-11-18.md)
<!-- END:editions -->

---

<!-- BEGIN:latest -->
# OpenFeature Community Update: Dec 2 to Dec 16, 2026

_A biweekly digest of the most notable pull requests, issues, and discussions across the [open-feature](https://github.com/open-feature) org._

## TL;DR

- **The shared flagd evaluator is adding bulk evaluation, incremental sync, and faster validation:** [flagd-evaluator#293](https://github.com/open-feature/flagd-evaluator/pull/293), [flagd-evaluator#307](https://github.com/open-feature/flagd-evaluator/pull/307), [flagd-evaluator#332](https://github.com/open-feature/flagd-evaluator/pull/332), and [flagd-evaluator#349](https://github.com/open-feature/flagd-evaluator/pull/349).
- **Rust SDK work is closing major spec v0.9 gaps:** [rust-sdk#216](https://github.com/open-feature/rust-sdk/pull/216), [rust-sdk#218](https://github.com/open-feature/rust-sdk/pull/218), and [rust-sdk#215](https://github.com/open-feature/rust-sdk/pull/215).
- **OFREP coverage is broadening:** Kotlin is exposing flag-set metadata in [kotlin-sdk-contrib#54](https://github.com/open-feature/kotlin-sdk-contrib/pull/54), Swift reached 0.1.1 in [ofrep-swift-client-provider#15](https://github.com/open-feature/ofrep-swift-client-provider/pull/15), and [openfeature.dev#1752](https://github.com/open-feature/openfeature.dev/pull/1752) adds missing providers to the ecosystem catalog.
- **flagd is tightening sync and telemetry behavior:** [flagd#2150](https://github.com/open-feature/flagd/pull/2150), [flagd#2152](https://github.com/open-feature/flagd/pull/2152), and the [flagd#2149](https://github.com/open-feature/flagd/issues/2149) proposal for per-replica identity.
- **Community maintainership is expanding:** [community#597](https://github.com/open-feature/community/pull/597) adds a Dart approver and [community#598](https://github.com/open-feature/community/pull/598) adds a Kotlin maintainer.

## Spec & Protocol
### Shipped

- **Provider lifecycle guidance now covers cache and application lifecycle failures:** [protocol#89](https://github.com/open-feature/protocol/pull/89) clarifies how failed context changes, stale responses, polling, and SSE should behave. It is guidance rather than a protocol wire change.

### Proposals to watch

- **Tracking can be supplied during provider initialization:** [spec#466](https://github.com/open-feature/spec/issues/466) proposes an optional `track` handler in the provider initialization object, so applications can use the tracking contract without extending a provider.

## flagd-evaluator rollout

[flagd-evaluator#272](https://github.com/open-feature/flagd-evaluator/issues/272) tracks how the evaluator can serve in-process, RPC or OFREP, and flagd-proxy paths.

- **Shipped:** [flagd-evaluator#293](https://github.com/open-feature/flagd-evaluator/pull/293) adds core and Go batch evaluation, using one pool checkout, context parse, and WASM call for a request. [flagd-evaluator#307](https://github.com/open-feature/flagd-evaluator/pull/307) exposes the matching `evaluateAll` APIs in Java, .NET, JavaScript, and Python. [flagd-evaluator#332](https://github.com/open-feature/flagd-evaluator/pull/332) and [flagd-evaluator#334](https://github.com/open-feature/flagd-evaluator/pull/334) make stateful and compile-cache updates incremental across the bindings.
- **Validation and contracts:** [flagd-evaluator#349](https://github.com/open-feature/flagd-evaluator/pull/349) adds `Off` validation and background validation for `Permissive`, while keeping `Strict` as the default. [flagd-evaluator#265](https://github.com/open-feature/flagd-evaluator/pull/265) aligns the public update result and flag-set metadata getter across bindings, including read-only metadata and a consistent `changedFlags` result.

## flagd & Operator
### flagd

- **Closed sync watchers no longer erase a client’s flags:** [flagd#2150](https://github.com/open-feature/flagd/pull/2150) prevents an empty configuration from being sent before a deadline or reconnect.
- **Telemetry configuration is receiving targeted fixes and a design proposal:** [flagd#2152](https://github.com/open-feature/flagd/pull/2152) binds the `--otel-reload-interval` flag, while [flagd#2149](https://github.com/open-feature/flagd/issues/2149) proposes an opt-in UUID `service.instance.id` for distinguishing replicas in Cloud Run telemetry.

## SDKs & Providers

- **Rust is implementing provider lifecycle and structured-value semantics:** [rust-sdk#216](https://github.com/open-feature/rust-sdk/pull/216) makes initialization fallible and moves it outside the registry lock, [rust-sdk#218](https://github.com/open-feature/rust-sdk/pull/218) adds provider events and handlers, and [rust-sdk#215](https://github.com/open-feature/rust-sdk/pull/215) adds null, list, and map context values plus JSON conversion. These breaking feature changes are still in flight.
- **OFREP clients are exposing more protocol surface:** [kotlin-sdk-contrib#54](https://github.com/open-feature/kotlin-sdk-contrib/pull/54) exposes read-only flag-set metadata from bulk responses. The Swift provider’s initial implementation progressed through [ofrep-swift-client-provider#8](https://github.com/open-feature/ofrep-swift-client-provider/pull/8) and released as 0.1.1 in [ofrep-swift-client-provider#15](https://github.com/open-feature/ofrep-swift-client-provider/pull/15), with SSE change notifications still tracked in [ofrep-swift-client-provider#9](https://github.com/open-feature/ofrep-swift-client-provider/issues/9).
- **The provider catalog is catching up with the ecosystem:** [openfeature.dev#1752](https://github.com/open-feature/openfeature.dev/pull/1752) adds Kotlin, Swift, Rust, PHP, and Ruby OFREP providers, while [rust-sdk-contrib#212](https://github.com/open-feature/rust-sdk-contrib/pull/212) proposes an AWS SSM provider.
- **Go is tightening event metadata to the specification:** [go-sdk#699](https://github.com/open-feature/go-sdk/pull/699) replaces unrestricted `map[string]any` values with spec-compatible strings, booleans, and numbers, with an explicit migration helper.

## Community & Governance

- **Maintainer coverage is expanding:** [community#597](https://github.com/open-feature/community/pull/597) adds leoromanovsky as a Dart approver, and [community#598](https://github.com/open-feature/community/pull/598) adds typotter as a Kotlin maintainer.

---

_Routine dependency bumps (renovate/dependabot) and automated release PRs are omitted from this digest._

_Generated on 2026-12-16. Covers activity from 2026-12-02 to 2026-12-16._
<!-- END:latest -->
