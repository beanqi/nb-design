---
name: nb-design
description: Software requirements analysis, system architecture design, and module design for engineering projects. Use when Codex is asked to turn a software idea or rough requirement into numbered Markdown docs under docs, clarify requirements with the user, evaluate whether the requirement is reasonable, design simple human-readable architecture, split modules, describe data flow, thread models, state machines, performance constraints, and create independently verifiable implementation work packages.
---

# NB Design

## Core Stance

Use this skill to turn thinking into durable engineering documents. Optimize for clarity, simplicity, and performance. Prefer the smallest design that satisfies the current requirement; do not add abstractions, extension points, frameworks, or future-proofing unless the current problem clearly needs them.

Write documents for humans who will implement and review the system. Make tradeoffs explicit, keep module boundaries understandable, and avoid impressive-looking design that increases code depth, data copying, or cross-thread coordination.

## Common Workflow

1. Classify the request as one of:
   - Requirements document
   - Overall architecture design
   - Module design
2. Gather local context before writing. Check existing `docs/`, related code, README files, and any requirement or design documents the user references.
3. Think through the request before producing the document:
   - Identify goals, users, scenarios, constraints, data, and external dependencies.
   - Find unclear, contradictory, risky, or oversized parts.
   - Suggest simpler or more useful feature adjustments when appropriate.
4. Communicate with the user when confirmation matters:
   - Ask concise questions for blocking ambiguity, product decisions, irreversible tradeoffs, or missing acceptance criteria.
   - Keep questions grouped and limited; prefer the few questions that change the design.
   - If details are non-blocking, continue with explicit assumptions and list open questions in the document.
5. Create or update a numbered Markdown document under `docs/`.
6. Do not require unit tests by default. Prefer independent runnable verification such as command-line runs, logs, API calls, demo flows, manual checks, or integration smoke checks.

## Document Numbering

Always place generated design documents in `docs/`. Create the directory if needed.

Follow the existing repository numbering convention if one exists. Otherwise use a three-digit prefix:

- `001-requirements-<topic>.md`
- `002-architecture-<topic>.md`
- `003-module-<module-name>.md`

Choose the next unused number by scanning `docs/` for existing numbered Markdown files. Use lowercase hyphenated topic names. Keep titles in the document human-readable even when filenames are compact.

## Requirements Document

Use this flow when the user describes a product idea, feature, workflow, or capability and wants requirements.

Before writing, clarify enough to avoid designing the wrong thing. Confirm:

- Core goal and success criteria
- Primary users or callers
- Main user journeys or system flows
- Inputs, outputs, data retention, and external systems
- Functional scope and explicit non-goals
- Performance, reliability, security, compatibility, or deployment constraints
- Acceptance and manual verification method

Evaluate whether the requirement is reasonable. Call out scope creep, missing edge cases, simpler alternatives, and feature optimizations that improve usefulness without inflating implementation complexity.

Do not impose a fixed document template. Follow any existing repository style; otherwise choose a compact Markdown structure that fits the problem. Make sure the document clearly records the requirement, decisions, assumptions, non-goals, open questions, and how the result can be accepted or manually verified.

Mark the document as confirmed only when the user has confirmed the relevant decisions. Otherwise make draft status and assumptions visible in natural prose or lightweight metadata.

## Overall Architecture Design

Use this flow when the user asks for system design, architecture, technical方案, or implementation planning across multiple modules.

Start from a confirmed or clearly stated requirement. If no requirement document exists, summarize the requirement and ask for missing decisions before committing to architecture that would be expensive to unwind.

Design principles:

- Keep architecture simple and readable.
- Divide modules by current responsibility and data ownership, not by speculative future extensibility.
- Keep data ownership explicit; avoid unnecessary copies.
- Minimize cross-thread access, locks, queues, and shared mutable state.
- Prefer direct calls and clear data flow over generic event buses or plugin layers unless the current system needs decoupling.
- Make the thread model and state transitions obvious.
- Treat performance as part of the design, especially hot paths, allocation/copy behavior, serialization, batching, and synchronization.

Do not impose a fixed architecture document template. Follow any existing repository style; otherwise choose sections that fit the design. Ensure the document covers the core design goals, module decomposition, data ownership and flow, threading/concurrency model, state model when relevant, key interfaces, error handling, performance considerations, observability, verification, and work breakdown.

When describing modules, include each module's responsibility, owned data, public interface, and dependencies. Avoid adding modules that only wrap one call or exist for future guesses.

When describing data flow, make the flow step by step. Use Mermaid diagrams when they clarify the design, but keep diagrams small enough to read.

When describing threading and concurrency, state which thread owns which data, where handoff occurs, and how backpressure or cancellation works if relevant.

When describing state, record states, transitions, and events. Use a state table or Mermaid state diagram when useful.

For work breakdown, split the implementation into chunks that fit within a 1M-context Codex session. Each chunk must be independently runnable and verifiable without relying only on unit tests. For each chunk include:

- Goal
- Files or modules likely touched
- Implementation notes
- Independent verification method
- Expected observable result, such as a log line, CLI output, API response, or UI behavior

## Module Design

Use this flow when the user asks for a concrete module design, usually derived from the architecture work breakdown.

Keep module design especially small. Prefer plain data structures, shallow call chains, and direct ownership. Avoid builders, factories, registries, inheritance, or generic abstractions unless the existing codebase already uses them and they reduce current complexity.

Do not impose a fixed module design template. Follow any existing repository style; otherwise use the simplest Markdown organization that explains the module. Ensure the document captures purpose, responsibilities and non-responsibilities, inputs and outputs, data structures, public interface, internal flow, state/lifecycle, threading and performance, error handling, logging/observability, implementation steps, and manual verification when those topics apply.

When describing data structures, keep fields minimal and define ownership. Prefer structures that are easy to inspect in logs and easy to pass without copying large payloads.

When describing public interfaces, include signatures or pseudocode only when they reduce ambiguity. Do not invent large APIs before the implementation needs them.

For manual verification, provide concrete checks such as:

- Run a command and inspect output
- Call an API endpoint and verify response shape
- Trigger a UI or service flow and inspect logs
- Confirm state transitions through observable events
- Compare before and after performance-sensitive logs or counters

## Output Behavior

When creating a document, actually write it to `docs/` unless the user explicitly asks only for a discussion. In the final response, mention the created file path, document number, and any unresolved questions or assumptions.

If the user is still in a discovery conversation, do not fake certainty. Ask the next useful question, or produce a clearly labeled draft when that is more useful than waiting.
