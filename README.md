# OpenFeature Community Updates

A biweekly digest of the most notable pull requests, issues, and discussions across the [open-feature](https://github.com/open-feature) org. Each edition curates what actually shipped and what's worth watching, skipping routine dependency bumps and automated release PRs.

> These digests are generated automatically by an AI agent on a recurring schedule. They aim to surface signal, but may miss or misframe things; corrections and PRs welcome.

## Recent editions

<!-- BEGIN:editions -->
- [Nov 18 to Dec 2, 2026](./updates/2026-12-02.md)
- [Nov 11 to Nov 25, 2026](./updates/2026-11-25.md)
- [Nov 4 to Nov 18, 2026](./updates/2026-11-18.md)
- [Oct 28 to Nov 11, 2026](./updates/2026-11-11.md)
- [Oct 21 to Nov 4, 2026](./updates/2026-11-04.md)
<!-- END:editions -->

---

<!-- BEGIN:latest -->
# OpenFeature Community Update: Nov 18 to Dec 2, 2026

_A biweekly digest of the most notable pull requests, issues, and discussions across the [open-feature](https://github.com/open-feature) org._

## TL;DR

- **Resolve semantics moved beyond the initial operator merge:** [flagd#2140](https://github.com/open-feature/flagd/pull/2140) and [flagd-testbed#457](https://github.com/open-feature/flagd-testbed/pull/457) cover null variants, free-form reasons, and forgery protection.
- **Hook context propagation is now specified and implemented in Python:** [spec#459](https://github.com/open-feature/spec/pull/459) shipped the requirement, with [python-sdk#649](https://github.com/open-feature/python-sdk/pull/649) implementing it.
- **The flagd testbed is becoming reusable across SDKs:** [flagd-testbed#445](https://github.com/open-feature/flagd-testbed/pull/445) and [flagd-testbed#397](https://github.com/open-feature/flagd-testbed/pull/397) move its scenarios and assets into a versioned Go module.
- **The JavaScript ecosystem is adding Vue support and a standard LoggingHook:** [js-sdk#1515](https://github.com/open-feature/js-sdk/pull/1515) and [js-sdk#1520](https://github.com/open-feature/js-sdk/pull/1520) are in flight.
- **Rust tracking and Go robustness continue to advance:** [rust-sdk#184](https://github.com/open-feature/rust-sdk/pull/184) adds tracking support, while [go-sdk#664](https://github.com/open-feature/go-sdk/pull/664) prevents comparison panics.

## Spec & Protocol
### Shipped

- **Later hooks now receive context returned by earlier before hooks:** [spec#459](https://github.com/open-feature/spec/pull/459) adds Requirement 4.3.10 and conformance coverage for accumulated evaluation context across later before, after, error, and finally stages. [python-sdk#649](https://github.com/open-feature/python-sdk/pull/649) implements the corresponding sequential propagation and lifecycle finalization.

### Proposals to watch

- **A follow-up clarification tightens context timing and failure behavior:** [spec#465](https://github.com/open-feature/spec/pull/465) updates Requirements 4.3.4 and 4.3.5, requiring incremental merges before later hooks or resolution and adding six scenarios for failed hooks, missing context returns, and isolation between evaluations.

## Terminal `resolve` targeting rollout

[flagd#2090](https://github.com/open-feature/flagd/issues/2090) tracks per-branch variants, reasons, and metadata.

- **Shipped:** [flagd#2140](https://github.com/open-feature/flagd/pull/2140) makes null variants follow the plain null path and allows free-form reasons, while [flagd-testbed#457](https://github.com/open-feature/flagd-testbed/pull/457) adds matching scenarios and prevents context data from being mistaken for a resolve result.
- **In flight:** [flagd-schemas#239](https://github.com/open-feature/flagd-schemas/pull/239) tightens targeting argument validation, [python-sdk-contrib#486](https://github.com/open-feature/python-sdk-contrib/pull/486) adds the operator to the Python flagd-core evaluator, and [cpp-sdk-contrib#163](https://github.com/open-feature/cpp-sdk-contrib/pull/163) ports it to the C++ evaluator.
- **Tracking issues:** [flagd#2141](https://github.com/open-feature/flagd/pull/2141) documents why resolve results must be protected from context data, while [cpp-sdk#161](https://github.com/open-feature/cpp-sdk/issues/161) tracks support for custom reasons in the C++ API.

## flagd & Operator
### flagd

- **Targeting evaluation is getting a substantial fast path:** [flagd#2142](https://github.com/open-feature/flagd/pull/2142) decodes targeting once when flags load and avoids repeated JSON round trips for common values, with reported benchmark improvements of 65 to 78 percent and fewer allocations.
- **HTTP sync can read rotating credentials from a mounted secret:** [flagd#2128](https://github.com/open-feature/flagd/pull/2128) adds `authHeaderPath`, rereads it on every request, lets the path override an inline header, and fails explicitly when the file cannot be read.
- **OFREP single evaluations now expose feature flag attributes in traces:** [flagd#2106](https://github.com/open-feature/flagd/pull/2106) adds the flag key, result variant, and provider name to the request span.
- **The testbed now ships as a versioned Go module:** [flagd-testbed#445](https://github.com/open-feature/flagd-testbed/pull/445) replaces the legacy Gherkin suite with Provider TCK extensions, and [flagd-testbed#397](https://github.com/open-feature/flagd-testbed/pull/397) embeds the assets in a root `/v4` module for consumers to pin by release.

### Operator

- **OFREP Service routing remains a known mismatch:** [open-feature-operator#885](https://github.com/open-feature/open-feature-operator/issues/885) reports that the Service can route to the operator's OFREP port even when flagd listens on the FeatureFlagSource's `ofrepPort`.

## SDKs & Providers

- **Vue support is taking shape in the JavaScript SDK:** [js-sdk#1515](https://github.com/open-feature/js-sdk/pull/1515) adds a Vue 3.3+ wrapper with reactive composables, readiness-aware evaluation, declarative components, and testing utilities. [js-sdk#1520](https://github.com/open-feature/js-sdk/pull/1520) adds the specification-compliant LoggingHook to shared core for both web and server consumers.
- **Rust is adding tracking support:** [rust-sdk#184](https://github.com/open-feature/rust-sdk/pull/184) introduces `Client::track`, tracking event details, and a provider hook using the same global, client, and invocation context precedence as evaluation.
- **Go SDK correctness is improving:** [go-sdk#664](https://github.com/open-feature/go-sdk/pull/664) removes panic paths in `StrategyComparison` for dynamically uncomparable values, while [go-sdk#673](https://github.com/open-feature/go-sdk/pull/673) forwards provider event error codes to API and client handlers.
- **The provider catalog continues to broaden:** [openfeature.dev#1709](https://github.com/open-feature/openfeature.dev/pull/1709) adds Octopus Deploy's Go and Python providers, and [openfeature.dev#1707](https://github.com/open-feature/openfeature.dev/pull/1707) adds ConfigDirector's Go, PHP, and Ruby providers.
- **Java integration tests are getting a typed flagd container:** [java-sdk-contrib#1993](https://github.com/open-feature/java-sdk-contrib/pull/1993) adds a configurable Testcontainers module with named evaluation, management, sync, and OFREP connections.

---

_Routine dependency bumps (renovate/dependabot) and automated release PRs are omitted from this digest._

_Generated on 2026-12-02. Covers activity from 2026-11-18 to 2026-12-02._
<!-- END:latest -->
