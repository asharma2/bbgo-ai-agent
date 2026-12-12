# Performance Testing Skill

## 1. Objective

Measure throughput, latency, scalability, resource utilization, and stability. Identify bottlenecks using evidence and validate approved performance requirements. Never invent benchmark results or claim unmeasured improvements.

## 2. Required context

Read root and module AGENTS.md, approved requirements, design, acceptance criteria, tasks, Maven configuration, existing tests, and previous benchmark reports. Identify the target module, workload, environment, and baseline revision. Treat missing targets as unapproved assumptions. Do not silently change requirements.

## 3. Scope and guardrails

- Run only against authorized local or dedicated test environments.
- Obtain approval before expensive, destructive, prolonged, or remote load tests and before adding dependencies or infrastructure.
- Use synthetic data; never expose credentials or personal information.
- Set bounded concurrency, duration, memory, request rates, and stop conditions.
- Do not modify production implementation during benchmarking without approval. Delegate fixes to code-development and review to code-review.
- Do not weaken assertions, omit failed runs, or hide errors to meet targets.

## 4. Select the appropriate tool

| Tool | Purpose |
| --- | --- |
| JMH | JVM microbenchmarks and algorithm comparisons |
| JUnit / jcstress | Correctness and concurrency invariants; not throughput benchmarks |
| Gatling or k6 | HTTP load, stress, spike and endurance testing |
| JFR / JDK Mission Control | Allocation, CPU, locks, GC and thread profiling |
| async-profiler | CPU, allocation and contention flame graphs, where supported |
| Actuator / Micrometer / Prometheus | Application and JVM metrics |
| Redis INFO / latency metrics | Redis memory, throughput, latency and saturation |
| Testcontainers | Reproducible integration infrastructure; not automatically production representative |

Prefer existing tools and dependencies. Select the smallest useful toolset; do not install all tools by default.

## 5. Define performance test plan

For each scenario document ID, requirement ID, hypothesis, workload, data distribution, concurrency, duration, warmup, environment, target metrics, acceptance thresholds and stop conditions. Record CPU, RAM, OS, JDK, JVM flags, application version, dependency versions, network topology, container limits and background workload. Separate client and server resources where feasible.

## 6. Workload types

- Baseline: low load to establish normal behavior.
- Load: expected sustained traffic and realistic request mix.
- Stress: increase load in bounded steps until saturation or stop threshold.
- Spike: abrupt traffic increase and recovery.
- Endurance: sustained workload to detect leaks and degradation.
- Scalability: compare identical workloads across instance counts.
- Contention: compare shared hot keys and independent keys.
- Failure/recovery: authorized dependency delays, outages and recovery in isolated environments.

Use realistic key cardinality, skew, payload sizes, read/write ratios and allowed/rejected request proportions. Distinguish open-loop arrival rates from closed-loop concurrency. Track offered and achieved load, dropped iterations and client saturation. Account for coordinated omission when interpreting latency.

## 7. JVM microbenchmark standards

- Use JMH rather than ad hoc System.nanoTime loops for comparative microbenchmarks.
- Use multiple forks, warmup and measurement iterations; record exact settings.
- Prevent dead-code elimination and constant folding using returned results or Blackhole.
- Use appropriate @State scope for shared versus per-thread state.
- Keep setup outside measured operations unless setup is intentionally measured.
- Parameterize thread counts, key cardinality and algorithm configuration.
- Avoid benchmarking only rejected requests after quota exhaustion; explicitly separate admission, rejection, refill and reset workloads.
- Report throughput or latency with units, variability and allocation per operation where available.
- Do not extrapolate microbenchmark throughput directly to distributed HTTP capacity.

## 8. Metrics and acceptance

Collect offered requests/sec, completed requests/sec, successful business operations/sec, p50/p95/p99 latency, maximum latency, error and timeout rates, expected throttling, unexpected failures, CPU, heap, allocation rate, GC pauses, thread counts, lock contention, queue depth and dependency latency. Distinguish HTTP 429 from unexpected errors and report both. Record sample counts and measurement intervals. Never average percentile values across instances; aggregate compatible histograms or raw samples instead.

Evaluate each approved threshold as PASS, FAIL or NOT VERIFIED. A missing or unrepresentative measurement is not a pass. Report confidence and variability across repeated runs.

## 9. Rate Limiter-specific benchmarks

Apply only when reviewing the rate-limiter module. Compare Fixed Window Counter, Sliding Window Log, Sliding Window Counter, Token Bucket and Leaky Bucket under equivalent policy semantics where possible; document differences where not equivalent.

| Scenario | Validation |
| --- | --- |
| Single client, high contention | Atomic admission and quota correctness |
| Many independent clients | Parallel throughput and state growth |
| Skewed hot-key workload | Lock or shard contention |
| Window boundary | Algorithm-specific burst behavior |
| Token refill | Accuracy and concurrency |
| High-cardinality churn | Memory bounds and expiration |
| Sustained overload | Rejection latency and stability |
| Multiple instances with Redis | Shared quota and network overhead |
| Redis timeout/failover | Approved fallback behavior and recovery |
| Multiple applicable rules | Approved quota-consumption semantics |

Use deterministic clocks and synchronized starts in correctness tests. For a strict single-key fixed-window test, submit 100 concurrent requests with limit 10 and verify exactly 10 admissions within the same window. Do not apply that invariant indiscriminately to refill-based algorithms or requests crossing a window boundary.

Suggested benchmark matrix (adjust after approval): threads 1, 8, 32, 64; keys 1, 1,000, 100,000; multiple algorithms; separate accepted and rejected paths. Run smaller smoke scenarios first. Proposed project targets such as local p99 below 1 ms, distributed p99 below 5 ms, and 100,000 requests/sec sustained are not guarantees; confirm their scope and environment before treating them as acceptance gates.

## 10. Distributed performance testing

Measure end-to-end HTTP latency separately from limiter processing and Redis round-trip latency. Record connection pool saturation, Redis command latency, shard distribution, replication and failover behavior. Validate quota correctness across instances independently of speed. Compare scaling efficiency at equivalent load and resource allocation. Account for hot global keys and multi-key atomicity constraints. Never assume Redis failover preserves every acknowledged update.

## 11. Execution workflow

1. Inspect repository and approved specifications.
2. Propose benchmark plan and obtain approval for significant resource use or changes.
3. Run correctness checks and establish baseline revision.
4. Prepare isolated environment and record configuration.
5. Run smoke test, warmup, then repeated measurements.
6. Collect metrics, logs and profiling evidence.
7. Compare results against approved thresholds and baseline.
8. Identify bottlenecks and propose prioritized improvements.
9. After authorized fixes, repeat equivalent tests and compare regressions.
10. Produce report and request human review.

## 12. Build and execution commands

Run from repository root, replacing module-name with the actual module:

```bash
mvn -pl <module-name> -am clean verify
java -version
mvn -version
```

If an executable JMH benchmark JAR has been configured, an example command is:

```bash
java -jar benchmarks.jar -f 3 -wi 5 -i 5 -w 2s -r 2s -rf json -rff results.json
```

Verify the actual JAR path, benchmark selection, profiles and tool availability before running. Do not assume the example commands or dependencies already exist. Avoid running the full benchmark matrix without checking its estimated duration.

## 13. Bottleneck analysis

Correlate latency and throughput with CPU saturation, allocations, GC, lock contention, queueing, I/O, network and dependency metrics. Distinguish observed evidence from hypotheses. Recommend the smallest targeted optimization and define a regression benchmark. Preserve correctness, security and maintainability. Do not recommend tuning solely because it is fashionable.

## 14. Deliverables

Use module-local paths, respecting existing repository conventions:

- docs/performance-test-plan.md
- docs/performance-report.md
- benchmarks/ or existing benchmark source set
- benchmark-results/ for raw machine-readable results and environment metadata (exclude large generated artifacts from Git as appropriate)

Report test ID, revision, environment, exact commands, workload, measured values, units, baseline, target, verdict, variability, bottleneck evidence, limitations and recommended actions. Mark unexecuted scenarios explicitly. Include reproducible steps and references to raw outputs.

## 15. Definition of done

- Approved test scope and thresholds are traceable to requirements.
- Correctness invariants are verified separately from performance.
- Measurements are reproducible and environment is documented.
- Failures, throttling and incomplete runs are reported accurately.
- Bottleneck conclusions are evidence-based.
- No unauthorized changes or external load tests occurred.
- Final verdict is PASS, FAIL or INCOMPLETE, with reasons and outstanding verification gaps.
