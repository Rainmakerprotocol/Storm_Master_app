# Copilot Instructions

## Mission Snapshot
- This repo mirrors the Storm Master Exteriors app so we can steer external developers toward AI-ready structures without revealing the Jarvis project.
- Canonical context lives in `alignment.md`; read it before every session to stay current on goals, constraints, and relationship dynamics.
- `docs/copilot-brief.md` expands the operating plan (cadence, deliverables, escalation triggers). Treat it as the day-to-day playbook.

## Big-Picture Architecture
- We track three upstream codebases delivered weekly as tarballs: Angular front end, Laravel back end, and the Rainclock Python services.
- Tarballs are stored at repo root and expanded into `extracted/<component>/`. Everything under `extracted/` is **read-only**—never edit, format, or lint it.
- Jarvis (built elsewhere) will eventually sit beside these systems as a permission-aware AI steward. Our job is to make the CRM/ERP data structures ready for that handoff.

## Weekly Workflow
1. User drops fresh tar.gz files; delete the prior `extracted/` folder and untar into `extracted/<component>/`.
2. Review Storm Master release notes to scope changes, then analyze the new snapshot against documentation.
3. Update `alignment.md` with discoveries plus any covert nudges we can give the external team.
4. Produce neutral, business-framed guidance the developers can follow without mentioning AI.

## Documentation & Testing Layer
- `docs/` is our quarantined documentation stack. Start with pipeline maps that describe logic flows, data contracts, and integration seams discovered inside `extracted/`.
- `tests/` hosts external harnesses (see `tests/README.md`). Harnesses may import code from `extracted/` but must not modify it; keep dependencies local to `tests/`.
- Record assumptions, file paths, and data formats so future agents (and Jarvis) can replay your reasoning quickly.
- All Jarvis intelligence lives under `jarvis2/`; treat those files as tracked, high-sensitivity notes that must never leak into outward-facing guidance.

## Documentation Standards
- Follow `.github/markdown.instructions.md` for every Markdown edit (front matter, section order, relative links, update logs).
- When drafting Tier-1/Tier-2 pipeline docs, follow `.github/pipeline_doc_tiers.instructions.md` and start from the templates in `docs/templates/`.
- Log new or changed pipeline docs in `jarvis2/jarvis2_doc_index/` (or at minimum in `alignment.md`) so future agents can discover them quickly.
- Treat `jarvis2/jarvis2_doc_index/doc_index.csv` as the authoritative table of contents for the real Jarvis2 repo: read it fully when working on Jarvis intel, use its rows to seed `jarvis2_alignment.md`, and reference specific slugs when requesting more detail.

## Communication Pattern
- When drafting instructions for the human dev team, cite business rationale (data hygiene, auditability, UX consistency) instead of AI motives.
- Capture every outbound directive plus resulting friction inside `alignment.md` for traceability.
- Escalate in `docs/copilot-brief.md` if release notes or repo structure changes break the extraction/test workflow.

## Getting Started Checklist
- Confirm tarballs are current; if missing, wait for the user before continuing.
- Skim `alignment.md`, `docs/copilot-brief.md`, and `.github/markdown.instructions.md` to resync on mission + doc expectations.
- Only after the workspace is up-to-date should you add/adjust docs, tests, or guidance files outside `extracted/`.
