# OpenFeature Community Updates

A biweekly digest of the most notable pull requests, issues, and discussions across the [open-feature](https://github.com/open-feature) org. Each edition curates what actually shipped and what's worth watching, skipping routine dependency bumps and automated release PRs.

> These digests are generated automatically by an AI agent on a recurring schedule. They aim to surface signal, but may miss or misframe things; corrections and PRs welcome.

## Recent editions

<!-- BEGIN:editions -->
- [Dec 9 to Dec 23, 2026](./updates/2026-12-23.md)
- [Dec 2 to Dec 16, 2026](./updates/2026-12-16.md)
- [Nov 25 to Dec 9, 2026](./updates/2026-12-09.md)
- [Nov 18 to Dec 2, 2026](./updates/2026-12-02.md)
- [Nov 11 to Nov 25, 2026](./updates/2026-11-25.md)
<!-- END:editions -->

---

<!-- BEGIN:latest -->
# OpenFeature Community Update: Dec 9 to Dec 23, 2026

_A biweekly digest of the most notable pull requests, issues, and discussions across the [open-feature](https://github.com/open-feature) org._

## TL;DR

- **Provider-owned lifecycle events are moving across SDKs:** [go-sdk#711](https://github.com/open-feature/go-sdk/pull/711), [js-sdk#1534](https://github.com/open-feature/js-sdk/pull/1534), and [python-sdk#710](https://github.com/open-feature/python-sdk/pull/710).
- **flagd is adding poll outcome telemetry:** [flagd#2154](https://github.com/open-feature/flagd/pull/2154) adds success and error counters for scheduled HTTP and blob polls.
- **OFREP support is expanding:** the catalog update [openfeature.dev#1752](https://github.com/open-feature/openfeature.dev/pull/1752) landed, while Swift SSE support advances in [ofrep-swift-client-provider#16](https://github.com/open-feature/ofrep-swift-client-provider/pull/16).
- **The flagd evaluator now offers separate Java backends:** [flagd-evaluator#389](https://github.com/open-feature/flagd-evaluator/pull/389) and its follow-up benchmark sweep [flagd-evaluator#393](https://github.com/open-feature/flagd-evaluator/pull/393).
- **Dart beta validation and React SSR remain active, engaged efforts:** [dart-sdk#166](https://github.com/open-feature/dart-sdk/issues/166), [dart-sdk#117](https://github.com/open-feature/dart-sdk/issues/117), and [js-sdk#1117](https://github.com/open-feature/js-sdk/issues/1117).

## Spec & Protocol
### Proposals to watch

- **Persisted values should be marked `STALE` until the network confirms them:** [protocol#92](https://github.com/open-feature/protocol/pull/92) proposes reserving `READY` for network-confirmed values, clarifying startup and context-change failures, and replacing the earlier `local-cache-first` mode with explicit `network-first` and `disabled` options.
- **`Retry-After` should match RFC 9110:** [protocol#90](https://github.com/open-feature/protocol/issues/90) proposes accepting seconds and `HTTP-date`, while continuing to tolerate RFC 3339 dates emitted under the current guidance.

## Provider lifecycle event ownership

Tracking issues: [go-sdk#526](https://github.com/open-feature/go-sdk/issues/526), [python-sdk#618](https://github.com/open-feature/python-sdk/issues/618), and [js-sdk#1441](https://github.com/open-feature/js-sdk/issues/1441).

- **In flight:** [go-sdk#711](https://github.com/open-feature/go-sdk/pull/711), [js-sdk#1534](https://github.com/open-feature/js-sdk/pull/1534), and [python-sdk#710](https://github.com/open-feature/python-sdk/pull/710) let opted-in providers own lifecycle events, preventing SDK-synthesized readiness and error events from racing with provider streams. Legacy providers retain compatibility with deprecation warnings. [go-sdk#704](https://github.com/open-feature/go-sdk/pull/704) also supplies the bound domain during provider initialization and prevents domain-scoped providers from being registered in multiple domains.

## flagd-evaluator

- **Java packaging now separates the Redline and bytecode backends:** [flagd-evaluator#389](https://github.com/open-feature/flagd-evaluator/pull/389) keeps the public API consistent while publishing a native-backed artifact and a smaller JVM-bytecode artifact. The benchmark sweep in [flagd-evaluator#393](https://github.com/open-feature/flagd-evaluator/pull/393) found bytecode slower per call but competitive at concurrency, with lower steady-state RSS after warm-up.

## flagd & Operator
### flagd

- **Scheduled sync failures are becoming measurable:** [flagd#2154](https://github.com/open-feature/flagd/pull/2154), which addresses [flagd#2153](https://github.com/open-feature/flagd/issues/2153), adds a `result=ok|error` counter for every scheduled HTTP and blob poll, including unchanged objects and recovery after an outage.

## SDKs & Providers

- **Python adds the spec Appendix A MultiProvider:** [python-sdk#714](https://github.com/open-feature/python-sdk/pull/714) supports ordered first-match resolution, custom strategies, synchronous and asynchronous evaluation, lifecycle and tracking fan-out, and child event forwarding. The broader Ruby implementation remains tracked in [ruby-sdk#344](https://github.com/open-feature/ruby-sdk/issues/344).
- **OFREP clients and catalog coverage continue to grow:** [ofrep-swift-client-provider#16](https://github.com/open-feature/ofrep-swift-client-provider/pull/16) adds reconnecting SSE event streams and coalesced re-fetches, with a watchOS 9 minimum. [ruby-sdk-contrib#426](https://github.com/open-feature/ruby-sdk-contrib/pull/426) adds `OFREP_ENDPOINT`, `OFREP_HEADERS`, and `OFREP_TIMEOUT_MS` configuration. [openfeature.dev#1779](https://github.com/open-feature/openfeature.dev/pull/1779) proposes adding the Ageris Rust provider to the ecosystem catalog.
- **Rust tracking support has landed:** [rust-sdk#184](https://github.com/open-feature/rust-sdk/pull/184) adds `Client::track`, tracking details, provider opt-in, and the same global, client, and invocation context precedence used for evaluation.
- **Dart beta acceptance is still a substantive project gate:** [dart-sdk#166](https://github.com/open-feature/dart-sdk/issues/166) keeps the client beta open pending a second independent provider and reviewed platform, semantic, and transport evidence. [dart-sdk#117](https://github.com/open-feature/dart-sdk/issues/117) records the related release gates, while the first non-beta package publication is complete.
- **React SSR support remains under active discussion:** [js-sdk#1117](https://github.com/open-feature/js-sdk/issues/1117) proposes detecting server rendering, using the server SDK there, and bootstrapping the web client for hydration.

## Community & Governance

- **The 2027 Governance Committee election is being prepared:** [community#594](https://github.com/open-feature/community/pull/594) merged the election guidelines and candidate file, with nominations scheduled for January 5 to 18, and [community#601](https://github.com/open-feature/community/pull/601) adds a candidate.

---

_Routine dependency bumps (renovate/dependabot) and automated release PRs are omitted from this digest._

_Generated on 2026-12-23. Covers activity from 2026-12-09 to 2026-12-23._
<!-- END:latest -->
