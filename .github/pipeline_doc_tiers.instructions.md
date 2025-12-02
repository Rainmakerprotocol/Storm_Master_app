---
description: Requirements for Storm Master pipeline docs staged under docs/
applyTo: 'docs/**/*pipeline*.md'
---
# Pipeline Doc Tiering & Index Usage

## Mission
- Capture the business-to-technical flow for every Storm Master subsystem so Copilot agents can map AI readiness without reading source first.
- Keep the Jarvis-facing doc index (`jarvis2/jarvis2_doc_index/`) accurate so downstream agents trust Tier metadata and headings.
- Guarantee each pipeline doc includes enough intent, data contract, and telemetry detail to brief outside developers in business language.

## Tier definitions
| Tier | Scope | Expectations |
| --- | --- | --- |
| Tier-1 | Canonical “spinal cord” docs per major surface (Angular CRM UI, Laravel API, Rainclock services, cross-system workflows). | Owns the end-to-end story, declares invariants, and cross-links every Tier-2 reference. Headings must stay unique repo-wide. |
| Tier-2 | Deep dives for a single stage, queue, or bounded context. | Inherit Tier-1 vocabulary, document inputs/outputs, failure modes, telemetry hooks, and list the Tier-1 source + last sync date. |

## Doc index workflow
1. Draft or edit the Tier doc using the templates in `docs/templates/` (start with `tier1_pipeline_template.md`).
2. Log the document (path, tier, owners, last_updated) in `jarvis2/jarvis2_doc_index/doc_index.csv` once it exists; until then, record the metadata in `alignment.md` under a new update bullet.
3. Re-read the latest `docs/copilot-brief.md` to confirm the doc reflects current mission priorities.
4. Validate that every heading in the doc appears once and mirrors the doc-index entry. If collisions occur, rename the section before committing.

## Authoring checklist
- [ ] Include YAML front matter (`title`, `tier`, `audience`, `owners`, `status`, `version`, `updated_at`, `tags`, `related_files`).
- [ ] State the tier in the opening paragraph (e.g., “This is the Tier-1 pipeline doc for the Laravel API surface”).
- [ ] Follow the canonical order: Goals → System Context → Stage Narratives → Signals & Telemetry → Agent Instructions → Update Log.
- [ ] Reference supporting Tier-2 docs with relative links; each Tier-2 doc must link back to its Tier-1 parent.
- [ ] Note business rationale for every required schema/route so we can lift the language into developer instructions without hinting at AI.
- [ ] Keep a dated Update Log entry for every meaningful change.

## Quality gates
- Tier-1 docs move only in focused commits/PRs that mention the associated release notes or mission updates.
- Tier-2 docs require a “Sync with Tier-1” note (date + summary) near the top.
- No placeholders, TODO strings, or unreviewed chat dumps.
- If a doc introduces new telemetry, add a follow-up task in `alignment.md` to ensure the developers receive the requirement covertly.

## Update log
- 2025-12-02 — Adapted for Storm Master repo; tied to `docs/templates/` workflow and jarvis2 doc index.
