# Tier‑1 Pipeline Document Template

> **Purpose:** This template defines a reusable Tier‑1 structure for documenting any pipeline in the Jarvis repo (LLM inference, tools, retrieval, voice, ingestion, etc.).  
> Replace bracketed text and stage names with pipeline‑specific content.

---

## 0. Instruction Block for Editors & AI Assistants

* This document is **Tier‑1**: it describes **system‑level behavior**, not code internals.
* All statements must be **backed by repo evidence** (code, tests, ADRs, design docs).
* Structure (H2s/H3s) should be preserved; add/remove major sections deliberately.
* Use the Working Notes section only as a temporary scratch space; clean it up before freeze.
* When hardening, follow the **Pass A / Pass B / Pass C** evidence cycle per stage, as described in the how‑to guide.

You can optionally add pipeline‑specific notes here.

---

## 1. 5W1H – Purpose & Context

### 1.1 Who

* Primary stakeholders (teams, roles).  
* Secondary stakeholders (operators, users, AI agents).

### 1.2 What

* What this pipeline does at a high level.  
* What kinds of inputs it accepts and outputs it produces.

### 1.3 Why

* Why this pipeline exists and what problems it solves.  
* What guarantees or SLAs it’s meant to provide.

### 1.4 Where

* Where this pipeline lives in the architecture.  
* Which systems call into it and which systems depend on it.

### 1.5 When

* When the pipeline is invoked (triggers, schedules, events).  
* When it’s considered idle, active, degraded, or failed.

### 1.6 How

* A short description of how the pipeline runs from BEGIN → END.  
* Mention the stages by name, but keep details for the stage sections.

---

## 2. Document Metadata

* **Version:** `v0.1.0`  
* **Last Updated:** `YYYY‑MM‑DD`  
* **Owner / Steward:** `Team / Role`  
* **Overall Status:** `Draft | In Progress | Hardened | Frozen`

Optional: add a *Freeze Note* once the document is frozen.

---

## 3. Global Pipeline Overview

### 3.1 Narrative Summary

A short paragraph that describes the pipeline from input to output in plain language.

### 3.2 High‑Level Stage List

List your major stages in order. For example:

1. Stage 1 – `<Stage Name>`  
2. Stage 2 – `<Stage Name>`  
3. Stage 3 – `<Stage Name>`  
4. …

The names here should match the H2 stage sections below.

---

## 3.3 How to Read This Document

* Start with Sections 1–3 for context and the global map.  
* Then read the stages in order from Stage 1 to the last Stage.  
* Use the Snapshot and Stage Matrix near the bottom to see status at a glance.  
* Use links to Tier‑2 docs/tests for implementation details.

---

## 3.4 Global Spine (Shared Backbone)

> Rename this to match your pipeline (e.g., “History & Retry Spine”, “Job Lifecycle Spine”).

Explain:

* What the spine is (e.g., shared event/logging/lifecycle backbone).  
* Which components participate (services, modules, logging subsystems).  
* How every request or event eventually passes through it.  
* Why downstream stages can assume its guarantees.  
* Evidence links (code, tests, docs).

---

## 3.5 Global Envelope (Shared Payload)

> Rename this to fit your pipeline (e.g., “Inference Envelope”, “Job Envelope”).

Explain:

* What the envelope contains (IDs, metadata, status, results).  
* Where it is first created/stamped.  
* How it is enriched at later stages (decisions, context, outputs).  
* How it is surfaced to callers or downstream systems.  
* Evidence links.

You can add a bullet list of envelope fields. For example:

* Request ID  
* Caller / tenant info  
* Policy / routing hints  
* Context / retrieval info  
* Completion status (success/error/timeout)  
* Result / output pointer

---

## 3.6 Fallback Modes, Session Lifecycle, and Global Controls

Explain:

* **Fallback modes** – how the pipeline responds when primary paths fail.  
* **Session lifecycle** – how start → continue → retry/reconnect → end is modeled.  
* **Global controls** – env flags, feature toggles, control‑plane knobs that affect behavior.

List key flags/controls as bullets. For example:

* `FLAG_A` – governs which backend is used.  
* `FLAG_B` – enables/disables a specific adapter.  
* `FLAG_C` – forces offline mode.

---

## 3.7 Assumptions & Guarantees

List:

* **Guarantees:** behaviors the pipeline always provides, with evidence.  
* **Assumptions:** conditions the pipeline relies on but does not enforce itself.

Example (adapt to your pipeline):

* Guarantees:
  * Every request is logged with a unique ID.
  * Retries reuse the same request ID and recorded history.
* Assumptions:
  * Upstream caller handles authentication.
  * External store enforces durability.

---

## 4. Stage Walkthrough (Per‑Stage Sections)

For each stage in the pipeline, copy this structure and adjust:

### `## 4. <Stage 1 Name>`

> **Purpose:** One sentence describing what this stage does.

#### Primary Path (e.g., Chat / Main Flow)

* **Overview / Summary**  
  Short paragraph explaining behavior at this stage on the primary path.
* **Inputs**  
  * Bullet list describing what enters this stage (envelope fields, flags, context, signals).  
* **Outputs / Downstream Dependencies**  
  * Bullet list describing what leaves this stage and where it goes next.  
* **Internal Systems (Tier‑1)**  
  * Bullet list naming the major components/services (no deep internals).  

#### Secondary Path / Other Modalities (if applicable)

Mirror the above structure for other modalities (e.g., Voice, Batch, CLI).

#### Status & Notes

* **Status:** `TODO | In Progress | Partial | Complete`.  
* **Known Gaps / Future Components:**  
  * Bullets describing missing behaviors or planned work.  
* **Evidence Links:**  
  * List of relevant code files, tests, and docs.  
* **Contradictions / Issues:**  
  * Any known inconsistencies with other sections.  
* **Notes for Future Passes:**  
  * What to revisit when new features land.

Repeat this for `## 5. <Stage 2 Name>`, `## 6. <Stage 3 Name>`, etc.

---

## 13. Snapshot & Stage Matrix

> Adjust numbering as needed.

### 13.1 Pipeline Snapshot

A short paragraph summarizing:

* Which stages are complete vs partial.  
* Key gaps (e.g., parity for certain transports).  
* Current high‑level risks or contradictions.

### 13.2 Stage Matrix

| Stage | Name | Paths Covered | Status | Top Gap |
|-------|------|---------------|--------|---------|
| 1 | `<Stage 1 Name>` | `Primary | Secondary` | `Complete` | `–` |
| 2 | `<Stage 2 Name>` | `Primary | Secondary` | `Partial` | `Missing X for Y` |
| … | … | … | … | … |

Populate this table based on the hardened stage content.

---

## 14. Contradiction Registry

| ID | Description | Sections Affected | Reality Source | Next Step |
|----|-------------|-------------------|----------------|----------|
| CR‑001 | `<Description>` | `Stage N, Section X.Y` | `Code / Test / Doc` | `<Plan>` |

Only track **true contradictions** here (not normal gaps).

---

## 15. Tier‑2 Document Index

List the deeper docs for this pipeline:

* `docs/...` – architecture details.  
* `tests/...` – validation suites.  
* `docs/observability/...` – metrics/telemetry spec.  
* Any other major ADRs.

---

## 16. Working / Future Notes

Use this section for **future‑looking reminders only**, for example:

* “When feature X lands, update Stage Y and the Stage Matrix row Z.”  
* “When transport W reaches parity, close CR‑00N and update Snapshot.”  
* “When telemetry Q is implemented, revise the Cross‑Cutting Concerns section.”

Once the document is frozen, this section should not contain missing content—only planned follow‑ups.

---

This template can be reused for any major pipeline in the Jarvis repo:
* LLM inference,
* tools/service orchestration,
* retrieval/RAG,
* voice/companion interaction,
* ingestion/indexing,
* scheduling/workflow,
* or any other BEGIN → END flow you want to document at Tier‑1.
