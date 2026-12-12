# Architecture Principles

## 1. Purpose and scope

These principles govern all modules in this repository. They apply to human and AI-generated designs, implementations and reviews. Module-specific requirements, architecture, algorithms and service-level objectives belong in module specifications. The parent POM is the source of truth for shared technology versions.

Use MUST for mandatory rules, SHOULD for defaults that may be overridden with documented justification, and MAY for optional practices. Exceptions to mandatory rules require explicit approval and an architecture decision record (ADR).

## 2. Core design principles

- MUST prioritize correctness, security and reliability over speculative optimization.
- SHOULD follow SOLID, KISS, DRY and YAGNI; avoid abstractions without a demonstrated need.
- SHOULD favor high cohesion, low coupling, composition over inheritance and explicit contracts.
- MUST make dependencies, side effects, invariants and ownership clear.
- SHOULD make incremental, reversible decisions and avoid premature distribution.

## 3. Architecture and modularity

- Each Maven module MUST have a clear responsibility and independently verifiable behavior.
- MUST avoid cyclic module dependencies and accidental coupling through shared mutable state.
- SHOULD separate domain logic, application orchestration and infrastructure adapters where complexity warrants it.
- Domain logic SHOULD remain independent of transport, persistence and framework concerns.
- Use layered, hexagonal or other architectural styles only when justified by requirements; do not mandate microservices.
- Shared libraries MUST have a demonstrated reuse case and stable ownership.

## 4. Technology standards

- Use Java 25, Maven and the Spring Boot version declared in the parent POM, unless explicitly approved otherwise.
- Prefer standard Java and Spring capabilities before adding external dependencies.
- MUST justify new dependencies, check compatibility, licensing and security risks, and avoid unnecessary version overrides.
- SHOULD use constructor injection, typed configuration and immutable value objects where appropriate.
- MUST keep secrets and environment-specific settings outside source code.

## 5. API and contract design

- MUST define inputs, outputs, validation, error semantics and compatibility expectations.
- SHOULD use consistent naming, appropriate HTTP semantics and machine-readable errors for HTTP APIs.
- MUST define timeout, retry and idempotency behavior where relevant.
- SHOULD evolve contracts compatibly; breaking changes require explicit migration plans.
- MUST validate untrusted input at trust boundaries and avoid exposing internal exception details.

## 6. Data architecture

- MUST define ownership, access patterns, integrity constraints, lifecycle and retention for persisted data.
- Select storage based on query patterns, consistency, durability, capacity and operational cost.
- SHOULD justify indexes and partition keys using expected workloads; consider write amplification and hot partitions.
- MUST define transaction boundaries and failure behavior; do not assume a local transaction spans remote systems.
- MUST plan schema migrations and recovery for persistent production data.
- Cache designs MUST define freshness, invalidation, eviction and source-of-truth behavior.

## 7. Concurrency and resource management

- MUST identify shared mutable state, invariants, atomicity boundaries and thread ownership.
- Prefer immutable data, confinement and standard concurrency primitives.
- Thread-safe collections do not automatically make compound operations atomic.
- Volatile visibility does not guarantee atomic read-modify-write operations.
- MUST bound queues, pools and externally driven resource consumption where feasible; define overload behavior.
- SHOULD avoid holding locks during blocking I/O and define consistent lock ordering.
- Virtual threads MAY simplify blocking concurrency but do not remove downstream resource limits.
- MUST make time-dependent logic testable; use monotonic time for elapsed durations where appropriate.

## 8. Distributed systems

- Introduce distributed components only when requirements justify their complexity.
- MUST define consistency, durability, availability and partition behavior for each critical operation.
- MUST account for partial failures, network delays, duplicate delivery, reordering and ambiguous outcomes.
- Local JVM synchronization does not provide cross-process atomicity.
- MUST explain the mechanism and failure assumptions behind distributed guarantees.
- SHOULD use idempotency, deduplication and explicit message-delivery semantics when applicable.
- Do not claim exactly-once effects without demonstrating the end-to-end mechanism and its limits.
- Evaluate replication, partitioning, coordination and reconciliation according to workload and correctness needs.

## 9. Reliability and resilience

- MUST define expected behavior for dependency failures, timeouts, overload and recovery.
- SHOULD use bounded retries with backoff and jitter for retryable operations; avoid retry amplification.
- Evaluate circuit breakers, bulkheads, backpressure and load shedding where justified.
- MUST define fail-open or fail-closed behavior when applicable, considering security and business impact.
- MUST distinguish transient errors from permanent failures and preserve diagnostic context.
- Production designs SHOULD define recovery objectives, backup and restore procedures where relevant.

## 10. Performance and scalability

- MUST derive performance targets from approved module requirements, not arbitrary repository-wide thresholds.
- SHOULD estimate throughput, concurrency, memory, storage and network usage with explicit assumptions.
- MUST document relevant algorithmic time and space complexity.
- Evaluate contention, skew, saturation, tail latency and resource growth.
- SHOULD measure before optimizing and compare against a reproducible baseline.
- MUST distinguish measured results from estimates; do not extrapolate local benchmarks into production guarantees without evidence.

## 11. Security and privacy

- MUST apply least privilege, secure defaults and defense in depth.
- MUST define authentication, authorization and trust boundaries when applicable.
- MUST protect sensitive data in transit and at rest according to requirements.
- MUST avoid hardcoded credentials, sensitive logs and unsafe deserialization.
- SHOULD use established cryptographic libraries and protocols rather than custom cryptography.
- MUST assess relevant abuse scenarios, dependency vulnerabilities and data exposure risks.

## 12. Observability

- SHOULD provide structured logs, meaningful metrics and tracing appropriate to system complexity.
- MUST avoid sensitive data and unbounded metric label cardinality.
- SHOULD propagate correlation identifiers across relevant boundaries.
- SHOULD monitor latency, traffic, errors and saturation for services; define domain-specific correctness metrics where needed.
- Health and readiness checks MUST reflect their intended operational semantics when deployed.

## 13. Testing and verification

- MUST trace implementation behavior to approved requirements and acceptance criteria.
- SHOULD use Red-Green-Refactor for incremental development.
- MUST test relevant positive, negative, boundary, concurrency and failure scenarios.
- Prefer deterministic tests and real infrastructure integration tests where infrastructure semantics matter.
- MUST NOT weaken valid assertions or disable tests to achieve a passing build.
- MUST report actual verification commands, outcomes and unverified guarantees.
- Performance testing complements correctness testing; neither substitutes for the other.

## 14. Deployment and operations

- SHOULD use reproducible builds, externalized configuration and environment-independent artifacts.
- MUST define startup, shutdown and resource cleanup behavior where applicable.
- Production changes SHOULD have rollout, rollback and compatibility strategies.
- Containers, orchestration and managed services MAY be used when justified; they are not mandatory for every module.
- MUST document operational dependencies and known limitations.

## 15. Architecture decision records

Create an ADR for significant, costly or difficult-to-reverse decisions. Record:

- Title, date and status (proposed, accepted, rejected or superseded).
- Context, requirements and constraints.
- Viable alternatives and evaluation criteria.
- Selected decision and rationale.
- Trade-offs, risks, consequences and validation approach.
- Migration or reversal strategy where applicable.

Store module-specific ADRs under the module's docs/adr/ directory; repository-wide decisions belong under root docs/adr/.

## 16. AI agent governance

- Read applicable AGENTS.md instructions, approved specifications and relevant skills before acting.
- MUST identify the target module and avoid unrelated changes.
- MUST surface ambiguities and distinguish assumptions from approved requirements.
- MUST NOT silently change architecture, requirements, dependencies or acceptance criteria.
- Follow approval gates defined by AGENTS.md; resolve conflicting instructions before implementation.
- MUST NOT fabricate build, test, review or benchmark results.
- Report decisions, evidence, limitations and blockers. Do not commit or push without authorization.

## 17. Architecture quality gate

Before approving a design or implementation, verify:

- [ ] Requirements and architectural decisions are traceable.
- [ ] Responsibilities, interfaces and dependencies are clear.
- [ ] Complexity and technology choices are justified.
- [ ] Data integrity, concurrency and consistency boundaries are defined where applicable.
- [ ] Failure, security and resource exhaustion risks are addressed.
- [ ] Performance targets and verification methods are defined where applicable.
- [ ] Testing, observability and operational needs are addressed.
- [ ] Assumptions, exceptions, risks and unresolved questions are documented.
- [ ] Required human approvals have been obtained.

Mark inapplicable checks with a rationale. An unverified mandatory requirement is not a passing quality gate.

## 18. Related repository guidance

- AGENTS.md: agent behavior, workflow and approval gates.
- .agents/.skills/: reusable execution procedures.
- <module>/specs/: module requirements, acceptance criteria and design.
- <module>/docs/: detailed architecture, ADRs and verification reports.

This document defines standards, not a mandatory infrastructure stack or a fixed architecture for every module.
