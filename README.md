# On-Prem Agentic Workflow for Reliable Automation

## Overview
This project demonstrates how to design safe, deterministic, agentic AI workflows
that operate in production-like environments with strict constraints around
data privacy, reliability, and debuggability.

The system processes unstructured operational inputs (emails, messages, tickets),
classifies them, produces structured summaries, and routes them downstream —
without relying on external AI APIs.

The focus is not intelligence alone, but controlled autonomy.

---

## Problem
Operational teams receive high volumes of unstructured messages
(invoicing issues, transaction verification, purchase disputes, etc.).

Challenges:
- Messages are long, vague, and inconsistent
- Manual triage slows response times
- Data cannot leave on-prem systems
- AI output must be predictable and auditable

---

## Design Principles
- Systems before models
- Rules first, AI where rules break
- Guardrails over raw intelligence
- Fail safely, never silently
- Debuggability is a feature

---

## Architecture

Flow:
1. Event ingestion via webhook
2. Rule-based preprocessing & validation
3. Agent-style LLM reasoning (local model)
4. Structured JSON output validation
5. Downstream persistence / routing
6. Fallback & retry mechanisms

The orchestration layer makes every step observable and repairable.

---

## Agent Behavior
The agent does NOT act freely.

It is constrained to:
- Classify intent
- Extract key entities
- Produce a structured summary
- Reject insufficient context explicitly

No guessing. No hallucinations.

---

## Prompt Strategy
- System prompts define strict scope
- Outputs must match a predefined schema
- Free-text responses are disallowed
- Uncertainty is surfaced, not hidden

---

## Reliability & Safety
- Schema validation on every output
- Explicit failure states
- Deterministic temperature settings
- Human-review friendly outputs
- Local inference for data isolation

---

## Why This Matters
This mirrors real production constraints:
- On-call systems
- Incident triage
- Operational automation
- Trustworthy AI decisions

The goal is assistive autonomy, not uncontrolled automation.

---

## Tech Stack
- n8n (orchestration)
- Python (validation & tooling)
- Local LLMs (Ollama / SmolLM-class)
- JSON Schema validation
- Event-driven workflows

---

## What This Is Not
- Not a chatbot
- Not a demo app
- Not prompt hacking
- Not dependent on cloud APIs

This is an engineering system.

---

## Author
Ankush Kulkarni  
Applied AI Engineer focused on reliable, production-grade AI systems
