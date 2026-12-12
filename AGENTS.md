# ByteByteGo — Agent Development Instructions

## Project Objective

Build production-oriented implementations of distributed system design problems using Java, Spring Boot and Open source technologies.

Each system design topic must be implemented as an independent Maven module.

## Technology Stack

- Java 25
- Spring Boot 4.2.0, subject to dependency availability
- Maven multi-module architecture
- JUnit 5
- Mockito
- Testcontainers
- PostgreSQL, Kafka, Scylla, Flink, Clickhouse, Metabase and Redis where required
- Docker

## Engineering Principles

- Follow SOLID, DRY, KISS and YAGNI principles.
- Prefer composition over inheritance.
- Use appropriate design patterns without unnecessary abstraction.
- Prefer immutable objects where practical.
- Ensure thread safety for shared mutable state.
- Separate domain logic from infrastructure.
- Avoid premature optimization.
- Document architectural trade-offs.

## Development Workflow

1. Read the project requirements.
2. Identify ambiguities and missing requirements.
3. Document assumptions and obtain approval.
4. Prepare high-level and low-level designs.
5. Define measurable acceptance criteria.
6. Create an incremental implementation plan.
7. Implement one task at a time.
8. Write and execute tests.
9. Review correctness, security and performance.
10. Update documentation.

## Agent Guardrails

- Do not generate implementation code before requirements and design approval.
- Do not introduce dependencies without justification.
- Do not modify unrelated modules.
- Do not silently change existing requirements.
- Do not disable failing tests to make builds pass.
- Do not claim tests passed unless they were executed successfully.
- Ask for clarification when architectural decisions are ambiguous.
- Report incomplete work, assumptions and known limitations.

## Testing Standards

- Cover positive, negative and boundary scenarios.
- Test concurrent access wherever applicable.
- Prefer deterministic tests.
- Avoid Thread.sleep() in unit tests.
- Use injectable time sources for time-dependent algorithms.
- Use integration tests for external infrastructure.
- Validate acceptance criteria before marking tasks complete.

## Definition of Done

A task is complete when:

- Implementation satisfies approved requirements.
- Maven compilation succeeds.
- Relevant tests pass.
- Concurrency and failure scenarios are addressed.
- Documentation is updated.
- Known limitations are explicitly recorded.

## Build Commands

Full repository:

`mvn clean verify`

Individual module:

`mvn -pl <module-name> -am clean verify`