# Test-Driven Development Skill

## 1. Objective

Deliver correct, maintainable, reproducible software through executable specifications. Test observable behavior and invariants, not implementation details. Coverage is a diagnostic, not proof of correctness.

## 2. Required context

This is a parent-level skill shared by all modules. Resolve the target module from the user request or approved task; ask if ambiguous. Do not hardcode module names, domain rules or acceptance thresholds.

Read root and applicable module AGENTS.md, approved requirements, acceptance criteria, design, ADRs, tasks, existing source and tests, and parent/module POMs. Identify the selected task, expected behavior, dependencies, and unresolved assumptions. Stop for clarification if a material requirement is ambiguous. Do not silently change approved behavior.

## 3. Technology standards

- Java 25 and the Spring Boot version managed by the parent POM.
- JUnit Jupiter and AssertJ where available; Mockito for external collaborators.
- Spring test slices for framework boundaries; full context tests only when justified.
- Testcontainers for real Redis, PostgreSQL, Kafka or other infrastructure when applicable.
- Maven Surefire for unit tests; Failsafe for integration tests when configured.
- JaCoCo for coverage when approved; use existing project dependencies first.
- Verify compatibility before introducing dependencies or changing build configuration.

## 4. Red–Green–Refactor workflow

1. Select one approved task and map its acceptance criteria to test cases.
2. RED: write the smallest meaningful failing test. Execute it and verify it fails for the expected missing behavior, not a broken environment. A missing API may require a minimal compiling skeleton.
3. GREEN: coordinate with code-development to implement the smallest correct behavior. Run the focused test and relevant existing tests.
4. REFACTOR: improve design without changing observable behavior. Run tests again.
5. Repeat for boundary, negative, concurrency and failure cases.
6. Run module verification and report actual outcomes.
7. Invoke code-review for independent assessment when required by AGENTS.md.

Do not rewrite a valid failing test merely to match implementation. If a test is wrong, explain why and correct it against the approved specification. For existing behavior, characterization tests may already pass; do not fabricate a RED result.

## 5. Test strategy

| Level | Purpose | Approach |
| --- | --- | --- |
| Unit | Domain logic and algorithms | Plain Java, deterministic fixtures |
| Component | Collaborating domain components | Real lightweight collaborators |
| API | HTTP contracts and validation | MockMvc or appropriate web test client |
| Integration | Infrastructure behavior | Testcontainers or approved isolated services |
| End-to-end | Critical user workflows | Minimal representative scenarios |
| Concurrency | Safety and progress invariants | Coordinated workers, bounded waits, stress tools |
| Property-based | Invariants across generated inputs | Approved library, reproducible seeds |

Prefer fast unit tests; do not mock the behavior being tested. Use real infrastructure for guarantees that mocks cannot establish. Delegate throughput and latency benchmarks to performance-test.

## 6. Test design standards

- Use Arrange–Act–Assert or Given–When–Then consistently.
- Name tests by scenario and expected outcome, e.g. shouldRejectInvalidInput.
- Use parameterized tests for meaningful input variations.
- Assert exact business outcomes, state changes, errors and relevant side effects.
- Cover valid, invalid, empty, null (where applicable), minimum, maximum and boundary inputs.
- Test overflow, duplicate requests, retries, cancellation and dependency failures where relevant.
- Keep fixtures small, independent and readable. Avoid shared mutable static state and order-dependent tests.
- Avoid excessive mocking, implementation-specific assertions and reflection into private state.
- Use unique test data and clean up resources even on failure.

## 7. Deterministic time and asynchronous testing

Inject java.time.Clock for wall-clock behavior or an explicit monotonic ticker for elapsed-time algorithms. Use controllable test clocks. Advance time explicitly instead of Thread.sleep(). Test exact boundary semantics, clock regression, long idle periods and precision. Use latches, barriers, futures or bounded condition polling for asynchronous behavior. Every wait must have a timeout; propagate worker exceptions and shut down executors in finally blocks. Do not depend on scheduler ordering.

## 8. Concurrency and distributed testing

- Coordinate simultaneous starts with CountDownLatch or CyclicBarrier; size worker pools to avoid barrier starvation.
- Assert invariants after all workers complete; capture every result and exception.
- Test contention on shared resources, independent operations, concurrent cleanup and state transitions where applicable.
- Repeat stress scenarios with bounded duration and reproducible inputs. Passing stress tests do not prove absence of races; review atomicity and happens-before relationships separately.
- Use jcstress only when justified and approved for JVM memory-model questions.
- For distributed tests, run independent application instances against shared infrastructure and verify cross-instance behavior.
- Test network timeout, duplicate delivery, retry, restart, failover and partial failure according to the approved consistency model.
- Never claim cluster or failover guarantees from a single-node container test.

## 9. Spring Boot and API tests

Validate request mapping, status codes, JSON schema, input validation, authentication, authorization and error contracts. Use test slices where suitable. Test real transaction boundaries, rollback, uniqueness constraints and isolation when applicable. Do not let test-managed transactions hide commit-time defects. Avoid external production services, credentials and destructive operations.

## 10. Module-specific test selection

Derive scenarios from the selected module's approved requirements, contracts and invariants. Do not assume any particular domain, algorithm, storage engine or architecture.

- Identify normal flows, invalid inputs, boundary conditions and state transitions.
- Verify isolation, authorization, data integrity and resource lifecycle where applicable.
- Test algorithm invariants and numerical precision where relevant.
- Test concurrent access, duplicate operations, retries and partial failures according to the approved guarantees.
- Validate external contracts and infrastructure behavior only for dependencies actually used by the module.
- Document why any test category is not applicable and distinguish unverified behavior from passing tests.
- Keep module-specific test matrices in the module's specifications or test documentation, not in this parent-level skill.

## 11. Coverage and regression policy

Map each acceptance criterion to one or more named tests. Every confirmed defect should have a regression test where feasible. Inspect branch coverage of critical logic, not just line coverage. Apply only approved coverage thresholds; do not invent a mandatory percentage. Never exclude difficult classes, weaken assertions, suppress failures or skip tests to meet a target. Record untested paths and reasons.

## 12. Maven execution

From repository root, set MODULE to the selected reactor module path and TEST_CLASS to the intended test class. Adapt commands to the actual build configuration and prefer the Maven wrapper when available:

```bash
mvn -pl "$MODULE" -am test
mvn -pl "$MODULE" -am clean verify
mvn clean verify
```

For a focused Surefire test in a reactor, when supported:

```bash
mvn -pl "$MODULE" -am -Dtest="$TEST_CLASS" -Dsurefire.failIfNoSpecifiedTests=false test
```

Inspect output to confirm the intended tests actually ran. Integration tests require the appropriate Failsafe bindings or existing project convention. Report missing Docker, unresolved dependencies, unsupported Java versions and unavailable infrastructure as blockers, not passing tests. Do not use skipTests as verification.

## 13. Deliverables and reporting

Keep tests under the module's src/test/java and resources under src/test/resources, following existing conventions. Update tasks and acceptance traceability only with verified results. Create docs/test-report.md when requested or required by repository instructions.

Report:

- Task and requirement IDs; test classes and scenarios.
- RED failure evidence and GREEN result where applicable.
- Commands executed, exit status, tests run, passed, failed, skipped and errors.
- Coverage if measured, including tool and scope.
- Concurrency and integration environment, seeds and limitations.
- Acceptance criteria status: PASS, FAIL, NOT VERIFIED.
- Remaining risks, blockers and next recommended action.

## 14. Agent guardrails

Do not modify unrelated modules, silently change requirements, add dependencies without justification, access production infrastructure, disable tests, or fabricate results. Obtain approval for significant architecture changes, destructive actions and resource-intensive workloads. In test-only mode, do not change production code; hand off GREEN implementation to code-development. In authorized TDD implementation mode, coordinate both skills within the approved task. Do not commit or push without authorization.

## 15. Definition of Done

- Approved acceptance criteria have meaningful executable tests or explicitly documented verification gaps.
- RED–GREEN–REFACTOR evidence is recorded where applicable.
- Relevant positive, negative, boundary, concurrency and integration scenarios are covered.
- Tests are deterministic, isolated, maintainable and bounded.
- Relevant Maven verification succeeds with intended tests executed.
- Failures, skipped tests and unavailable infrastructure are disclosed.
- No unresolved blocking defects; otherwise mark the task incomplete.
