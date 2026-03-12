<p align="center">
  <img src="assets/tartesium_banner.png" width="900">
</p>

# Tartesium

Event Intelligence for understanding complex systems through immutable event histories.

Tartesium is an experimental architecture concept in which system behavior is analyzed from event structure over time, not from static snapshots.

<p align="center">
<img src="https://img.shields.io/badge/status-early%20development-orange">
<img src="https://img.shields.io/badge/focus-event%20intelligence-blue">
<img src="https://img.shields.io/badge/architecture-event--driven-green">
<img src="https://img.shields.io/badge/ai-causal%20systems-purple">
</p>

---

## Overview

Modern systems continuously emit events, signals, and interactions. Those event streams encode how a system evolves over time, but analysis is often built around static snapshots or predefined models.

Tartesium explores Event Intelligence as a way to use immutable event histories as the primary source of truth for understanding system behavior.

---

## Why This Project

Most systems optimize for transaction execution and operational state, but not for explainable understanding of how behavior emerges over time.

Tartesium exists to investigate a deterministic, explainable approach where:

- history is preserved as first-class data,
- state can be reconstructed from that history,
- insights remain traceable to observable events.

---

## Concept Model

Event Intelligence model:

`Events -> History -> State -> Insight`

Conceptual flow:

```text
[Events] --> [Immutable History] --> [Deterministic State Projection] --> [Explainable Insight]
```

---

## Core Idea

The project is based on an event-centric view of systems:

- Events represent observable facts.
- Event history provides an immutable record.
- State is reconstructed as a deterministic projection of history.
- Insight is extracted from event structures and temporal patterns.

This framing favors traceability, deterministic reconstruction, and explainable analysis.

---

## Core Principles

- `Events as source of truth`: System history is represented as immutable event streams.
- `State as projection`: State is reconstructed from event history.
- `Deterministic reconstruction`: The same events always produce the same state.
- `Explainability by design`: Every insight must be traceable to observed events.
- `Evaluation separated from action`: Focus on understanding systems, not executing actions.

---

## Application Domains

The Event Intelligence approach is intended to be domain-agnostic and applicable to event-rich environments such as:

- Industry
- Cybersecurity
- Finance
- Healthcare
- Tourism
- Energy

---

## Architecture Perspective

Tartesium aligns with:

- Event-driven systems
- Event sourcing
- Complex systems analysis
- Explainable intelligence
- Causal reasoning over temporal data

Potential analysis capabilities:

- Causal inference from event histories
- Predictive modeling over event streams
- Structural behavior analysis over time
- Explainable intelligence grounded in observed system facts

---

## Repository Structure

Current public repository surface:

```text
.
├── README.md
└── assets/
    └── tartesium_banner.png
```

---

## Status

Tartesium is in early-stage development.

Current technical focus:

- Immutable event stream storage
- Deterministic state reconstruction
- Explainable behavior analysis primitives

---

## Future Work

- Formalize a minimal event model and schema conventions
- Define deterministic projection patterns
- Establish evaluation criteria for explainability
- Publish reference experiments on synthetic and real event data

---

## Website

Website: https://tartesium.com

---

## Author

Antonio Cala Hurtado  

LinkedIn: https://www.linkedin.com/in/antoniocalahurtado/
