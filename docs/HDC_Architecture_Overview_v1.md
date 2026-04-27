# HDC Architecture Overview v1

**Status:** Public research preview  
**Scope:** High-level architecture only; no private canon, implementation code, or operational secrets  
**Date:** 2026-04-27

## One-line definition

**HDC (Hierarchical Development Cognition)** is a governance-first AI architecture for controlling, auditing, and improving AI-assisted development workflows through runtime authority, evidence tracking, and bounded capability claims.

## Architecture principle

HDC is built around a simple control principle:

> No output, action, artifact, pattern, or capability claim should be trusted merely because an AI system produced it.

Every meaningful system behavior should pass through an explicit boundary: runtime authority, contract, trace, validation, evidence, promotion, and claim discipline.

## Public architecture map

![HDC Architecture Preview](../assets/hdc_architecture_preview.svg)

A Mermaid source version is available at [`../assets/hdc_architecture_preview.mmd`](../assets/hdc_architecture_preview.mmd).

## Governed self-learning loop

```text
Runtime Request
  -> Runtime Authority
  -> Runtime Contracts
  -> Lane-Based Execution
  -> Trace / Evidence Layer
  -> Artifact Validation
  -> Pattern Mining
  -> Concept Formation
  -> Promotion Gates
  -> Retrieval / Application
  -> Runtime Verdict
  -> Bounded Capability Claims
```

## 1. Runtime Authority

The Runtime Authority layer controls how requests enter and move through HDC. Its purpose is to prevent hidden execution paths, uncontrolled tool calls, direct model-to-action shortcuts, untracked patching or workflow mutation, and informal success being treated as system capability.

In HDC, runtime authority is not the same as model intelligence. A model may generate a suggestion, but the system decides whether that suggestion is admissible, executable, traceable, or claim-bearing.

## 2. Runtime Contracts

Runtime contracts define what each part of the system is allowed to accept, emit, transform, or claim. A contract may define allowed input classes, expected output classes, transition rules, boundary conditions, fail-closed behavior, evidence requirements, and escalation or stop conditions.

The contract layer exists to stop vague task execution from silently turning into broad autonomy.

## 3. Lane-Based Execution

HDC separates execution into bounded lanes such as language, code, governance, logic, structured-data, and integration or bridge workflows.

Each lane has its own authority limits, validation requirements, and claim boundary. A result in one lane does not automatically prove capability in another lane.

## 4. Trace / Evidence Layer

The trace and evidence layer records what happened during execution, including request metadata, lane selection, artifact references, generated outputs, failure classes, validation results, governance verdicts, metrics, and audit anchors.

This layer exists because trustworthy AI-assisted development requires inspectable system behavior, not just plausible output.

## 5. Artifact Validation

HDC treats artifacts as untrusted until validated. Artifacts may include language outputs, code outputs, intent contracts, audit records, trace records, repair candidates, and governance reports.

Validation checks whether an artifact is structurally valid, contract-aligned, non-bypassing, and suitable for its claimed purpose.

## 6. Pattern Mining

Pattern mining observes repeated structures in traces, failures, outputs, and validation results. The goal is not to memorize answers. The goal is to discover repeatable system-level patterns such as recurring failure modes, stable repair patterns, recurring ambiguity classes, useful workflow constraints, repeated governance violations, and reusable improvement signals.

A pattern is only a candidate until validated.

## 7. Concept Formation

Concept formation compresses validated patterns into reusable learning units. A concept should carry evidence, source traces, scope boundaries, rollback conditions, limitation markers, and allowed or forbidden uses.

In HDC, concept formation is not broad autonomous learning. It is bounded pattern-to-concept compression under governance.

## 8. Promotion Gates

Promotion gates decide whether a pattern or concept is allowed to become reusable inside the system.

Promotion should require more than a single successful example. A promoted concept should pass checks for repeatability, boundary safety, evidence sufficiency, non-regression, traceability, no hidden authority expansion, no claim inflation, and rollback readiness.

Promotion is intentionally conservative.

## 9. Bounded Capability Claims

HDC separates system behavior from system claims.

A workflow may succeed locally, but that does not automatically justify a broad claim such as general coding agent, autonomous software engineer, production-ready agent runtime, general chatbot capability, or broad AI safety verifier.

A claim is only allowed when it is supported by evidence, scoped to a boundary, and admitted through governance.

## Current bounded reading

The current public reading of HDC is:

> HDC is a bounded governance-first research prototype for AI-assisted development, focused on runtime authority, evidence tracking, artifact validation, pattern learning, and disciplined capability claims.

HDC does **not** currently claim broad autonomy, production readiness, or general agent capability.
