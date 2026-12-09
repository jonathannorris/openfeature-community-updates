# OpenFeature Community Updates

A biweekly digest of the most notable pull requests, issues, and discussions across the [open-feature](https://github.com/open-feature) org. Each edition curates what actually shipped and what's worth watching, skipping routine dependency bumps and automated release PRs.

> These digests are generated automatically by an AI agent on a recurring schedule. They aim to surface signal, but may miss or misframe things; corrections and PRs welcome.

## Recent editions

<!-- BEGIN:editions -->
- [Nov 25 to Dec 9, 2026](./updates/2026-12-09.md)
- [Nov 18 to Dec 2, 2026](./updates/2026-12-02.md)
- [Nov 11 to Nov 25, 2026](./updates/2026-11-25.md)
- [Nov 4 to Nov 18, 2026](./updates/2026-11-18.md)
- [Oct 28 to Nov 11, 2026](./updates/2026-11-11.md)
<!-- END:editions -->

---

<!-- BEGIN:latest -->
# OpenFeature Community Update: Nov 25 to Dec 9, 2026

_A biweekly digest of the most notable pull requests, issues, and discussions across the [open-feature](https://github.com/open-feature) org._

## TL;DR

- **A shared flagd evaluator contract is taking shape:** [flagd#2145](https://github.com/open-feature/flagd/pull/2145), [flagd#2146](https://github.com/open-feature/flagd/pull/2146), [flagd-testbed#472](https://github.com/open-feature/flagd-testbed/pull/472), and [flagd-evaluator#157](https://github.com/open-feature/flagd-evaluator/pull/157).
- **Fallback semantics are being separated from provider defaults:** [flagd#2147](https://github.com/open-feature/flagd/issues/2147) proposes one evaluator-level `FALLBACK` contract while providers continue to report `DEFAULT`.
- **The Dart SDK is working through stable-release gates:** [dart-sdk#167](https://github.com/open-feature/dart-sdk/issues/167), [dart-sdk#166](https://github.com/open-feature/dart-sdk/issues/166), and [dart-sdk#165](https://github.com/open-feature/dart-sdk/issues/165).
- **Flagd integrations are broadening in Ruby and Swift:** [ruby-sdk-contrib#379](https://github.com/open-feature/ruby-sdk-contrib/issues/379), [ruby-sdk-contrib#378](https://github.com/open-feature/ruby-sdk-contrib/issues/378), [ofrep-swift-client-provider#9](https://github.com/open-feature/ofrep-swift-client-provider/issues/9), and [ofrep-swift-client-provider#12](https://github.com/open-feature/ofrep-swift-client-provider/issues/12).

## Spec & Protocol
### Proposals to watch

- **Providers may be able to supply tracking at initialization:** [spec#466](https://github.com/open-feature/spec/issues/466) proposes an optional `track` handler in the provider initialization object, allowing clients to use the tracking contract without extending a provider implementation.
- **Structure evaluations may get an explicit scalar rule:** [spec#464](https://github.com/open-feature/spec/issues/464) proposes defining structures as maps or lists and returning `TYPE_MISMATCH` when a boolean, string, or number is requested as a structure.
- **OFREP retry headers could align with HTTP semantics:** [protocol#90](https://github.com/open-feature/protocol/issues/90) proposes accepting seconds or an RFC 9110 `HTTP-date`, while retaining RFC 3339 parsing for compatibility with existing servers.

## flagd evaluator convergence

[flagd#2147](https://github.com/open-feature/flagd/issues/2147) tracks whether evaluator-level results should distinguish `FALLBACK` from provider-level `DEFAULT`.

- **Shipped:** [flagd-evaluator#157](https://github.com/open-feature/flagd-evaluator/pull/157) makes the Rust/WASM core report `FALLBACK` for an undetermined variant and `ERROR` with `FLAG_NOT_FOUND` for unknown flags, while its Go, Java, .NET, JavaScript, and Python wrappers expose `DEFAULT`. [flagd-testbed#472](https://github.com/open-feature/flagd-testbed/pull/472) exposes evaluator features and flags through Go, released in [flagd-testbed#473](https://github.com/open-feature/flagd-testbed/pull/473).
- **In flight:** [flagd#2145](https://github.com/open-feature/flagd/pull/2145) adds a dependency-free Go `flagd/api` Evaluator interface and a native core adapter. [flagd#2146](https://github.com/open-feature/flagd/pull/2146) adds the matching Go testkit and runs 163 scenarios with 898 steps against core.

## flagd & Operator
### flagd

- **Client-supplied file selectors are becoming opt-in:** [flagd#2144](https://github.com/open-feature/flagd/pull/2144) disables `file:` selectors by default in the flagd proxy, preserving an explicit opt-in for debugging and load tests.

## SDKs & Providers

- **Dart is closing its conformance and publication gaps:** [dart-sdk#167](https://github.com/open-feature/dart-sdk/issues/167) tracks requirement-indexed evidence and stable client 0.0.1 gates, [dart-sdk#166](https://github.com/open-feature/dart-sdk/issues/166) covers a shared contract suite against two providers, and [dart-sdk#165](https://github.com/open-feature/dart-sdk/issues/165) covers server 0.9 conformance, migration fixtures, and external-provider validation.
- **Ruby is assembling a full flagd provider path:** [ruby-sdk-contrib#371](https://github.com/open-feature/ruby-sdk-contrib/issues/371) tracks the in-process evaluation core, with [ruby-sdk-contrib#379](https://github.com/open-feature/ruby-sdk-contrib/issues/379) adding lifecycle, configuration, and events, [ruby-sdk-contrib#378](https://github.com/open-feature/ruby-sdk-contrib/issues/378) adding file mode, and [ruby-sdk-contrib#376](https://github.com/open-feature/ruby-sdk-contrib/issues/376) adding the in-process `resolve` operator.
- **The Swift OFREP provider is moving beyond its initial implementation:** [ofrep-swift-client-provider#9](https://github.com/open-feature/ofrep-swift-client-provider/issues/9) proposes SSE change notifications and change-detection modes, [ofrep-swift-client-provider#10](https://github.com/open-feature/ofrep-swift-client-provider/issues/10) adds local persistence, and [ofrep-swift-client-provider#12](https://github.com/open-feature/ofrep-swift-client-provider/issues/12) adds dynamic request headers.

## Community & Governance

- **The 2027 Governance Committee election is scheduled:** [community#593](https://github.com/open-feature/community/issues/593) opens nominations from Jan 5 to Jan 18, with voting from Jan 25 to Feb 8. [community#594](https://github.com/open-feature/community/pull/594) adds the election guidelines, candidate list, three open seats, and the charter's cross-employer endorsement requirement.

---

_Routine dependency bumps (renovate/dependabot) and automated release PRs are omitted from this digest._

_Generated on 2026-12-09. Covers activity from 2026-11-25 to 2026-12-09._
<!-- END:latest -->
