# HDC Research Preview

**HDC (Hierarchical Development Cognition)** is a governance-first AI architecture for controlling, auditing, and improving AI-assisted development workflows through runtime authority, evidence tracking, and bounded capability claims.

This repository is a **public research preview**, not the full internal HDC codebase. It explains the research direction, architecture boundary, and responsible-use posture of HDC before any broader release.

## What HDC is

HDC is an independent solo research project focused on making AI-assisted development more governable, auditable, and evidence-based.

Instead of treating an AI-generated output as automatically valid, HDC separates:

- generation from validation;
- action from authority;
- evidence from claims;
- local success from general capability;
- experimentation from production readiness.

The central idea is that an AI-assisted development system should not only produce outputs. It should also expose how those outputs were produced, what authority path was used, what evidence supports them, and what capability claims are allowed or forbidden.

## Problem HDC addresses

Modern AI coding assistants and agentic development tools are increasingly powerful, but they often lack strong governance surfaces:

- developers cannot always control or inspect the runtime path used by an AI system;
- tool calls, generated files, patches, tests, and reasoning traces may be disconnected;
- agents can drift from the intended task or authority boundary;
- capability claims are easy to overstate and hard to verify;
- small teams and solo researchers usually lack institutional safety infrastructure.

HDC investigates this gap between AI capability and AI trustworthiness.

## High-level architecture

HDC is organized around a governed self-learning loop:

```text
Runtime Request
  -> Runtime Contracts
  -> Lane-based Execution
  -> Unified Trace / Evidence
  -> Artifact Validation
  -> Pattern Mining
  -> Concept Formation
  -> Promotion Gates
  -> Bounded Capability Claims
  -> Runtime Verdict
```

The current preview focuses on the following public-facing layers:

1. **Runtime Authority** — controls how requests enter and move through the system.
2. **Runtime Contracts** — define allowed inputs, outputs, transitions, boundaries, and fail-closed behavior.
3. **Lane-based Execution** — separates language, code, governance, and other domain workflows.
4. **Trace / Evidence Layer** — records structured evidence of system behavior.
5. **Artifact Validation** — prevents generated outputs from being treated as valid by default.
6. **Pattern Mining** — discovers repeatable observations from traces and failures.
7. **Concept Formation** — compresses validated patterns into reusable learning units.
8. **Promotion Gates** — prevent premature promotion of weak or non-repeatable patterns.
9. **Bounded Capability Claims** — only allow claims supported by evidence inside a defined boundary.

See [`docs/HDC_Architecture_Overview_v1.md`](docs/HDC_Architecture_Overview_v1.md) for details.

## Why governance-first AI-assisted development matters

AI-assisted development is moving from passive suggestion toward active workflow participation. As that happens, the important question is no longer only whether AI can generate useful output. The deeper question is whether AI-assisted workflows can be bounded, auditable, safe to iterate, resistant to drift, and honest about their actual capability.

HDC explores governance as a first-class architectural layer, not as an after-the-fact review step.

## Current status

HDC is currently a **solo research project** and **bounded prototype**.

Current truthful status:

- research preview only;
- governance-first architecture under active development;
- bounded language/code/governance workflow experiments;
- runtime authority, trace, artifact, pattern, concept, and promotion-gate design under development;
- not a production system;
- not an autonomous software engineer;
- not a general coding agent claim;
- not a broad AI safety certification system.

This repository intentionally does **not** publish the full private research canon, internal implementation code, API keys, private benchmark artifacts, or local development environment details.

## Repository contents

```text
README.md
NOTICE.md
.gitignore
docs/
  HDC_Research_Brief_v1.md
  HDC_Architecture_Overview_v1.md
  HDC_Responsible_Use_Statement_v1.md
  HDC_Publication_Boundary_v1.md
assets/
  hdc_architecture_preview.svg
  hdc_architecture_preview.mmd
```

## Intended audience

This preview is intended for AI governance researchers, AI-assisted development tool builders, independent AI researchers, small teams exploring responsible agentic workflows, and organizations interested in runtime authority, evidence tracking, and bounded capability claims.

## Contact

**Tri Nguyen Minh**  
Independent AI Researcher, Vietnam  
Email: `hdc.research.contact [at] gmail [dot] com`  

