# Tartesium

<p align="center">
  <img src="assets/tartesium_banner.png" width="900">
</p>

**Event Intelligence for understanding complex systems.**

Tartesium is an experimental architecture concept exploring how complex system behavior can be understood through structured event histories rather than static state snapshots.

The project investigates how event streams can serve as the primary epistemic foundation for deterministic system analysis and explainable insight generation.

<p align="center">
<img src="https://img.shields.io/badge/status-early%20development-orange">
<img src="https://img.shields.io/badge/focus-event%20intelligence-blue">
<img src="https://img.shields.io/badge/architecture-event--driven-green">
<img src="https://img.shields.io/badge/ai-causal%20systems-purple">
</p>

---

## Overview

Modern systems continuously emit events, signals, and interactions.  
Those event streams encode how a system evolves over time, but analysis is often built around static snapshots or predefined models.

Tartesium explores **Event Intelligence** as a conceptual architecture where immutable event histories act as the primary source of truth for understanding system behavior.

Instead of asking *"what is the current state?"*, the approach asks:

> **What sequence of events produced this state?**

---

## Live Demo

Tartesium includes a live, business-facing demo that shows how event histories translate into explainable customer behavior and decisions.

**Supermarket demo**
- Segment-level insights and recommended actions
- Customer timelines, profiles, and explainable evaluations
- Global view of behavioral clusters

Demo entry point:
https://www.tartesium.com/demo/supermarket

Direct demo URL:
https://tartesium-demo-supermarket.vercel.app

---

## Why This Project

Most modern systems optimize for:

- Transaction execution
- Operational state
- Throughput and performance

But they rarely optimize for **explainable understanding of how behavior emerges over time**.

Tartesium investigates an alternative approach where:

- History is preserved as **first-class data**
- System state becomes a **projection of event history**
- Insights remain **traceable to observable facts**

This allows analysis that is deterministic, reproducible, and explainable.

---

## Publication Scope

This repository intentionally focuses on the conceptual and research layers of Event Intelligence.

Implementation details, experimental systems, and internal technical designs are not currently published.

---

## Concept Model

Event Intelligence model:

`Events -> History -> State -> Insight`

Conceptual flow:

```text
[Events] -> [Immutable History] -> [Deterministic State Projection] -> [Explainable Insight]
```

Interpretation:

- **Events** represent observable facts.
- **History** stores events as immutable sequences.
- **State** is reconstructed deterministically from event history.
- **Insight** emerges from analyzing event structures and temporal patterns.

---

## Core Idea

The project is based on an **event-centric view of systems**.

Key assumptions:

- Events represent **observable facts about system behavior**
- Event history provides an **immutable record of system evolution**
- State can be **reconstructed deterministically**
- Insight can be extracted from **temporal event structures**

This framing favors:

- Traceability
- Deterministic reconstruction
- Explainable analysis

---

## Core Principles

**Events as source of truth**  
System history is represented as immutable event streams.

**State as projection**  
State is reconstructed from event history.

**Deterministic reconstruction**  
The same events always produce the same state.

**Explainability by design**  
Every insight must be traceable to observed events.

**Evaluation separated from action**  
The focus is on understanding system behavior, not executing system actions.

---

## AI and Machine Learning Perspective

Tartesium is not primarily an AI system.  
However, the Event Intelligence model provides a strong structural foundation for AI-driven analysis.

Immutable event histories create structured temporal datasets that can support:

- Predictive modeling over event streams
- Anomaly detection in behavioral patterns
- Causal inference over temporal sequences
- Explainable AI grounded in observable events

In this architecture:

`Event Intelligence -> Structural data layer`  
`AI / ML models -> Analytical layer`

AI operates on top of deterministic event histories, improving interpretability and traceability.

---

## Application Domains

The Event Intelligence approach is domain-agnostic and applicable to event-rich environments such as:

- Industry
- Cybersecurity
- Finance
- Healthcare
- Tourism
- Energy

Any system where behavior unfolds through **observable events over time** can potentially benefit from this model.

---

## Architecture Perspective

Tartesium aligns conceptually with:

- Event-driven systems
- Event sourcing
- Complex systems analysis
- Explainable intelligence
- Causal reasoning over temporal data

Potential analysis capabilities include:

- Causal inference from event histories
- Predictive modeling over event streams
- Structural behavior analysis over time
- Explainable intelligence grounded in system events

---

## Research Directions

Tartesium is currently an exploratory architecture concept.  
Future work will focus on investigating how Event Intelligence can be formalized and applied to real-world systems.

Potential research directions include:

**Event model formalization**

Define a minimal, domain-agnostic event model capable of representing observable system facts across heterogeneous environments.

**Deterministic state projections**

Explore projection mechanisms that reconstruct system state deterministically from immutable event histories.

**Explainability grounded in events**

Investigate how explanations of system behavior can be derived directly from event structures rather than opaque models.

**Temporal pattern analysis**

Study how structural patterns in event sequences reveal system dynamics and emergent behavior.

**Causal inference over event streams**

Evaluate methods for identifying causal relationships between events in complex system histories.

**AI-assisted analysis of event histories**

Explore how machine learning models can operate on structured event histories to support prediction, anomaly detection, and pattern discovery.

In this research direction, Event Intelligence acts as the structural foundation upon which analytical and AI-based techniques can operate.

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

Tartesium is currently in **early conceptual development**.

Current technical focus:

- Immutable event stream storage
- Deterministic state reconstruction
- Explainable behavior analysis primitives

---

## Future Work

Planned exploration areas include:

- Formalizing a minimal event model and schema conventions
- Defining deterministic projection patterns
- Establishing evaluation criteria for explainability
- Publishing reference experiments on synthetic and real event datasets
- Investigating AI-driven analysis over structured event histories

---

## Website

https://tartesium.com

---

## Author

Antonio Cala Hurtado  

LinkedIn:  
https://www.linkedin.com/in/antonio-cala-hurtado-92681a28
