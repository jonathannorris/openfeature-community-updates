# OpenFeature Community Updates

A biweekly digest of the most notable pull requests, issues, and discussions across the [open-feature](https://github.com/open-feature) org. Each edition curates what actually shipped and what's worth watching, skipping routine dependency bumps and automated release PRs.

> These digests are generated automatically by an AI agent on a recurring schedule. They aim to surface signal, but may miss or misframe things; corrections and PRs welcome.

## Recent editions

<!-- BEGIN:editions -->
- [Dec 16 to Dec 30, 2026](./updates/2026-12-30.md)
- [Dec 9 to Dec 23, 2026](./updates/2026-12-23.md)
- [Dec 2 to Dec 16, 2026](./updates/2026-12-16.md)
- [Nov 25 to Dec 9, 2026](./updates/2026-12-09.md)
- [Nov 18 to Dec 2, 2026](./updates/2026-12-02.md)
<!-- END:editions -->

---

<!-- BEGIN:latest -->
# OpenFeature Community Update: Dec 16 to Dec 30, 2026

_A biweekly digest of the most notable pull requests, issues, and discussions across the [open-feature](https://github.com/open-feature) org._

## TL;DR

- **The flagd `resolve` rollout has reached the schema and most mainline providers:** [flagd#2090](https://github.com/open-feature/flagd/issues/2090), [flagd-schemas#238](https://github.com/open-feature/flagd-schemas/pull/238), [go-sdk-contrib#1181](https://github.com/open-feature/go-sdk-contrib/pull/1181), [java-sdk-contrib#1979](https://github.com/open-feature/java-sdk-contrib/pull/1979), [js-sdk-contrib#1669](https://github.com/open-feature/js-sdk-contrib/pull/1669), [python-sdk-contrib#486](https://github.com/open-feature/python-sdk-contrib/pull/486), [dotnet-sdk-contrib#782](https://github.com/open-feature/dotnet-sdk-contrib/pull/782), and [cpp-sdk-contrib#163](https://github.com/open-feature/cpp-sdk-contrib/pull/163).
- **The spec is opening two dynamic-context proposals:** explicit bulk evaluation in [spec#472](https://github.com/open-feature/spec/pull/472) and per-evaluation provider options in [spec#473](https://github.com/open-feature/spec/pull/473).
- **OFREP event streams are moving into more providers:** [.NET contrib#814](https://github.com/open-feature/dotnet-sdk-contrib/pull/814) adds reconnection and configuration-change handling, while [openfeature.dev#1765](https://github.com/open-feature/openfeature.dev/pull/1765) and [openfeature.dev#1786](https://github.com/open-feature/openfeature.dev/pull/1786) propose new OFREP ecosystem entries.
- **flagd is adding explicit schema enforcement and evaluation hardening:** [flagd#2159](https://github.com/open-feature/flagd/pull/2159), [flagd#2164](https://github.com/open-feature/flagd/pull/2164), and [flagd#2162](https://github.com/open-feature/flagd/pull/2162).
- **Community infrastructure is moving toward one maintainer source of truth:** [community#614](https://github.com/open-feature/community/issues/614), [community-tooling#132](https://github.com/open-feature/community-tooling/pull/132), and [.project#7](https://github.com/open-feature/.project/pull/7).

## Spec & Protocol
### Shipped

- **OFREP cache behavior now covers contexts without a targeting key:** [protocol#87](https://github.com/open-feature/protocol/pull/87) documents evaluating anonymous contexts without raising `TARGETING_KEY_MISSING`, while avoiding persistence of an identity-free result and clearing a prior keyed entry when the key is removed.

### Proposals to watch

- **Provider lifecycle documentation now permits `STALE` from more states:** [spec#476](https://github.com/open-feature/spec/pull/476) adds `NOT_READY -> STALE` and `ERROR -> STALE`, aligning the diagram with provider-owned lifecycle events and the earlier cache discussion.
- **Dynamic-context SDKs may gain explicit bulk evaluation:** [spec#472](https://github.com/open-feature/spec/pull/472) proposes ordered per-entry client evaluations and optional provider bulk resolution, while [spec#473](https://github.com/open-feature/spec/pull/473) proposes passing provider-specific options to one evaluation.
- **Provider conformance and CI are becoming more visible:** [spec#417](https://github.com/open-feature/spec/issues/417) tracks a cross-language provider suite covering values, errors, lifecycle, and events, and [spec#475](https://github.com/open-feature/spec/issues/475) proposes running contrib checks per provider and only for changed providers.

## Resolve operator rollout

Tracking issue: [flagd#2090](https://github.com/open-feature/flagd/issues/2090).

- **Shipped across the schema and provider integrations:** [flagd-schemas#238](https://github.com/open-feature/flagd-schemas/pull/238) defines the terminal operator for a variant, reason, and rule metadata. The Go, Java, JavaScript, Python, .NET, and C++ integrations landed in [go-sdk-contrib#1181](https://github.com/open-feature/go-sdk-contrib/pull/1181), [java-sdk-contrib#1979](https://github.com/open-feature/java-sdk-contrib/pull/1979), [js-sdk-contrib#1669](https://github.com/open-feature/js-sdk-contrib/pull/1669), [python-sdk-contrib#486](https://github.com/open-feature/python-sdk-contrib/pull/486), [dotnet-sdk-contrib#782](https://github.com/open-feature/dotnet-sdk-contrib/pull/782), and [cpp-sdk-contrib#163](https://github.com/open-feature/cpp-sdk-contrib/pull/163).
- **In flight:** [flagd#2166](https://github.com/open-feature/flagd/pull/2166) updates the hosted schema, playground, and documentation. Rust support remains deferred in [rust-sdk-contrib#175](https://github.com/open-feature/rust-sdk-contrib/issues/175).

## flagd & Operator
### flagd

- **Schema validation can now be selected per deployment:** [flagd#2159](https://github.com/open-feature/flagd/pull/2159) adds `OFF`, `WARN`, and `FAIL` modes to flagd and flagd-core, keeping `WARN` as the default and retaining the last valid configuration in `FAIL` mode.
- **Evaluation paths are being hardened:** [flagd#2164](https://github.com/open-feature/flagd/pull/2164) prevents cross-flag state leakage, rejects unsupported variant types, and avoids a v1 `ResolveAll` panic. [flagd#2162](https://github.com/open-feature/flagd/pull/2162) adds reporting-only benchmarks for bulk evaluation, targeting, typed resolution, and configuration loading.
- **Sync and testbed reliability improved:** [flagd#2150](https://github.com/open-feature/flagd/pull/2150) stops a closed watcher from sending an empty configuration, while [flagd-testbed#484](https://github.com/open-feature/flagd-testbed/pull/484) fixes lost `/change` listeners.

### Operator

- **Injected flagd sidecars can receive the configured telemetry endpoint:** [open-feature-operator#888](https://github.com/open-feature/open-feature-operator/pull/888) wires `sidecarConfiguration.otelCollectorUri` into the injected sidecar.

## SDKs & Providers

- **OFREP stream support reaches .NET:** [dotnet-sdk-contrib#814](https://github.com/open-feature/dotnet-sdk-contrib/pull/814) discovers streams during initialization, reconnects with backoff and fresh credentials, emits `ProviderConfigurationChanged` after `refetchEvaluation`, and avoids caching flag values.
- **The OFREP ecosystem is broadening:** [openfeature.dev#1765](https://github.com/open-feature/openfeature.dev/pull/1765) proposes Signpost providers for JavaScript, Python, Go, and Java plus its OFREP API. [openfeature.dev#1786](https://github.com/open-feature/openfeature.dev/pull/1786) proposes a CompanyFlags OFREP API with bulk ETags and event streams.
- **SDK state and conformance fixes continue:** [go-sdk#685](https://github.com/open-feature/go-sdk/pull/685) avoids a panic when replacing an uncomparable provider, [go-sdk#721](https://github.com/open-feature/go-sdk/pull/721) resets evaluation state on shutdown for reuse, and [rust-sdk#214](https://github.com/open-feature/rust-sdk/pull/214) starts running the OpenFeature Gherkin conformance suite.

## Community & Governance

- **The community repository may become the single home for CNCF project metadata:** [community#614](https://github.com/open-feature/community/issues/614) lays out a migration from `.project`, including maintainer-team permissions, website references, and the cutover plan. No changes are planned until the source-of-truth and permission questions are settled.
- **Maintainer synchronization is now automated:** [community-tooling#132](https://github.com/open-feature/community-tooling/pull/132) generates `.project` `maintainers.yaml` from community workgroups, and [.project#7](https://github.com/open-feature/.project/pull/7) adds the daily workflow that opens updates.

---

_Routine dependency bumps (renovate/dependabot) and automated release PRs are omitted from this digest._

_Generated on 2026-12-30. Covers activity from 2026-12-16 to 2026-12-30._
<!-- END:latest -->
