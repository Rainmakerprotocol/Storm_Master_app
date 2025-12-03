# Alignment Log

> Audience: GitHub Copilot assistants that need a living brief of the Storm Master covert-alignment mission. Keep language optimized for AI comprehension and future agent handoffs.

## 2025-12-02 Context Overview

### Storm Master App Development

- Nearly three years of external development on the Storm Master Exteriors CRM/ERP, yet the product still feels unfinished.
- Communication with the human dev team remains difficult, especially when clarifying expectations and progress.
- The team insists they avoid AI-generated code, and their output shows little evidence of AI assistance or planning for it.

### Integration Goals & Current Friction

- The existing architecture lacks a clear path for introducing AI-driven capabilities, creating a planning gap.
- You are simultaneously learning the requirements and trying to direct the team, leading to ongoing frustration.
- Development across the Jarvis and Storm Master tracks is drifting apart because the primary team resists AI planning conversations and dismisses tooling references as "hallucinations."
- The external developers are being paid to pursue a direction they do not fully grasp, while you lack confidence that their data models, routes, and features will support the future AI layer.
- Attempts to discuss AI collaboration strain the relationship further, leaving almost no direct coordination on how to prepare the platform for Jarvis.

### Jarvis Project Snapshot

- In parallel, you are building the "Jarvis Project" in VS Code with Copilot: an offline, air-gapped, self-healing, self-monitoring, agentic, self-coder AI.
- Jarvis is envisioned as the intelligence layer that will connect to the Storm Master application and transform it from "dumb" software into "smart" software.
- Supporting docs exist for deeper dives, but we are keeping the conversation focused and linear for now.
- Jarvis remains in active development and is not yet ready for integration; once mature, it will act as Storm Master’s permission-aware steward, trained on company data to guide the app and assist employees safely.
- You have roughly 6–9 months before Jarvis training begins, so you want to gently steer the current build toward AI-friendly data structures that can ingest 14 years of fragmented company data when the time comes.

### Covert Alignment Strategy

- Goal is to partner here on a covert alignment effort: review the existing app code, surface required adjustments, and translate them into neutral language updates the external team can adopt without exposing the AI roadmap.
- Plan to track progress week-by-week, assessing how each set of developer tasks nudges the CRM/ERP toward Jarvis-ready data models, routes, and features.
- Communications to the dev team must never reveal the ultimate AI intent; instead, directives will focus on general best practices and business-driven requirements that coincidentally establish the needed AI scaffolding.
- Current access constraints mean the authoritative repo lives in Accentspark; you cannot open it directly with Copilot but can periodically download tar.gz bundles for the Angular front end, Laravel back end, and Rainclock Python services to mirror the latest code locally.
- We will import those bundles into this workspace as needed, mindful of any integration caveats, so we can perform offline analysis before crafting developer-facing guidance.
- Working plan: place the three tar.gz archives at the repo root, extract each into a matching subfolder under a new `extracted/` directory, and treat both the archives and their extracted mirrors as read-only references—no code, document, or test edits will be made directly.
- A separate root-level `docs/` directory will hold our evolving guidance and research; it will stay completely decoupled from anything inside `extracted/`, ensuring the documentation layer remains an independent artifact.
- First operational step is to author pipeline documents that map the logic flow and system interactions across the imported codebases. These will serve as an information pipeline that keeps discovery fluid while producing repo-grade documentation future AI agents can traverse.
- Documentation standards will adapt as understanding deepens; the immediate goal is clarity and navigability rather than rigid formatting.
- Parallel effort: establish a quarantined `tests/` directory at the repo root where we can craft harnesses and verification helpers against the read-only `extracted/` content without modifying it directly, mirroring the same separation rules that govern `docs/`.
- `tests/README.md` defines the guardrails for any harnesses we add; consult it before introducing tooling that touches the mirrored systems.
- Operations cadence: each week you will replace the three tar.gz bundles with the latest drops, remove the prior `extracted/` contents, and have me re-expand the archives to ensure we always analyze a fresh snapshot whose structure should remain mostly stable.
- Weekly release notes from the Storm Master team will guide our diff focus so we can isolate their changes quickly; any naturally obtainable metadata that improves discoverability will be converted into neutral change requests to streamline future reviews for us and, eventually, Jarvis.
- Copilot-facing execution details live in `docs/copilot-brief.md`; that brief must always treat this alignment log as the canonical context before acting.
- Latest snapshot (2025-12-02) extracted successfully into `extracted/angular`, `extracted/laravel`, and `extracted/rainclock`; treat each directory as read-only reference material for this cycle.
- Root `.gitignore` now excludes both `tarball/` and `extracted/` so the mirrored drops never leak into commits.
- Created `jarvis2/` with an expanded README covering mission, constraints, and an index for nested assets. `jarvis2/jarvis2_doc_index/` now tracks document metadata expectations, and the new `jarvis2/jarvis_future_designs/` folder captures forward-looking integration concepts under its own guardrails.
- `jarvis2/jarvis2_doc_index/doc_index.csv` is a mirror of the standalone Jarvis2 repo (not this Storm Master workspace); read it end-to-end to understand available Jarvis artifacts, then cite those rows when seeding `jarvis2_alignment.md` or when requesting additional intelligence.
- `.github/pipeline_doc_tiers.instructions.md` and `.github/markdown.instructions.md` were refactored for this repo; `.github/copilot-instructions.md` now references both so every agent follows the same documentation standards, including the requirement to start from `docs/templates/` when writing pipeline docs and to log major Markdown changes here.
- `jarvis2_alignment.md` now follows the Tier-1 pipeline template so Jarvis intelligence capture matches the same documentation standards we expect from future pipeline docs.
- `docs/laravel_understanding.md` now captures API.txt, env, middleware, Gmail Pub/Sub, console command, OpenPhone, RainClock Wi-Fi, deposit-queue, payroll/timecard, Angular front-end wiring, and RainClock Python firmware insights from the 2025-12-02 drop; next review should validate queue wiring plus RainClock ↔ Rainclock Python interactions before drafting outbound guidance for the external Laravel team.
- Scheduler insight: `app/Console/Kernel.php` still carries only the default comments—no `schedule()` registrations—so any Gmail, OpenPhone, RainClock, or deposit cron must live in ops-level cron/systemd files we don’t have. Flag this gap in future release-note requests so we can map the automation layer.
- Latest Laravel sweep added coverage for crew orchestration (`app/Repositories/CrewRepository.php`), job readiness checklists (`CheckListJobRepository.php` + `CheckListHistory`), cancellation timelines (`JobCancelRepository.php` + `MasterComment` HTML blocks), and the `AuditTrailRepository` undo pipeline. See `docs/laravel_understanding.md` for details; continue mining adjacent repositories (Crew change logs, checklist masters, audit UI) next pass.
- Follow-on research just mapped the Angular Time Card module (filters, drawers, approval history grid) to `TimeCardController`, `TimeCardDispute*`, `ApprovePayHistoryController`, and `TempTimeCardMessageController`. Documented service endpoints (`/rm-check-web`, `/match-punch`, `/store-temporary-punch`, etc.) still lack route definitions in this drop, so we need the upstream `routes/api.php` to confirm middleware before handing guidance to the external team.
- Alignment check (2025-12-02): confirmed with the user that we’ll keep iterating together—Copilot handles code archaeology plus documentation/test/agent layers, while the external dev team stays focused on the data layer we steer through covert guidance. Continue expanding `docs/laravel_understanding.md` with every pass, logging questions/gaps here whenever we need deployment assets (cron/systemd, env toggles, release notes) to move forward.
- 2025-12-03 sweep: documented the Angular dispute drawers and `TimeCardDisputeService`, flagged that `TimeCardChangeHistoryController`/`TimeCardLabourAccuredController` are still empty shells, and completed the RainClock firmware review (`rm1.py`, `archiver.py`, `wifi2.py`). New findings logged in `docs/laravel_understanding.md`: maintenance vs. low-power device modes, rescue-mode polling via `/api/check-rescue-mode`, unauthenticated Wi-Fi credential fetches, and the static `write_keyfobs`/`maintenance_keyfobs` CSVs that only refresh when ops pushes a new `config/app.txt`. Still waiting on `routes/api.php` to confirm whether those RainClock endpoints rely on IP allowlists or need proper auth.
