---
name: requirement-analysis
description: Analyze system design problems, identify functional and non-functional requirements, clarify assumptions, estimate capacity and define measurable acceptance criteria before implementation.
---

# Requirement Analysis Skill

## Objective

Convert a system design problem into an approved, implementation-ready specification.

## Inputs

- System design problem statement
- Business objectives
- Existing repository instructions
- Technology constraints
- User-provided requirements

## Workflow

### Step 1: Understand the problem

Identify:

- Business objective
- Target users
- Primary use cases
- System boundaries
- Existing constraints

### Step 2: Clarify requirements

Identify missing or ambiguous requirements.

Ask relevant questions instead of silently making architectural assumptions.

### Step 3: Define functional requirements

Assign a unique identifier to each requirement.

For every requirement, document:

- Requirement ID
- Description
- Priority
- Expected behaviour
- Acceptance criteria

### Step 4: Define non-functional requirements

Evaluate:

- Throughput
- Latency
- Availability
- Scalability
- Consistency
- Security
- Fault tolerance
- Observability
- Maintainability

### Step 5: Estimate capacity

Estimate:

- Requests per second
- Peak traffic
- Concurrent users
- Memory requirements
- Storage requirements
- Network bandwidth

Clearly distinguish assumptions from confirmed requirements.

### Step 6: Identify edge cases

Evaluate:

- Concurrent operations
- Invalid inputs
- Boundary conditions
- Dependency failures
- Resource exhaustion
- Duplicate requests
- Recovery scenarios

### Step 7: Define implementation scope

Separate requirements into:

- P0: Minimum viable implementation
- P1: Distributed implementation
- P2: Production enhancements
- Out of scope

### Step 8: Produce specification

Create or update:

- specs/requirements.md
- specs/acceptance-criteria.md

## Constraints

- Do not generate implementation code.
- Do not select an architecture prematurely.
- Do not introduce unnecessary infrastructure.
- Do not treat unconfirmed assumptions as approved requirements.

## Completion Criteria

- Requirements are uniquely identifiable.
- Acceptance criteria are measurable.
- Assumptions are documented.
- Open questions are identified.
- Implementation scope is clearly defined.
- Human approval is obtained before proceeding to design.