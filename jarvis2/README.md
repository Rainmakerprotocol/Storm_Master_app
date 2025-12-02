# Jarvis 2 Workspace

This quarantined workspace stages intelligence about the Jarvis project so we can plan the eventual bridge into the Storm Master application. Unlike the read-only mirrors in `extracted/`, artifacts here are under active authorship and **must remain versioned** (do not add `jarvis2/` to `.gitignore`).

## Purpose
- Centralize design notes, alignment research, and integration assets that describe how Jarvis will steward Storm Master data.
- Provide Copilot agents with a sandbox to reason about Jarvis-specific workflows without exposing that intent to the external dev team.

## Constraints
- Contents are sensitive: do not copy back into guidance shared with the outside developers.
- Keep references one-way; you may link from Jarvis docs to Storm Master materials, but never edit files inside `extracted/`.
- Maintain clear timestamps and authorship notes so future agents can trace lineage of every artifact.

## Directory Index
| Path | Description | Expected Content |
| --- | --- | --- |
| `jarvis2/README.md` | This file | Mission, constraints, index |
| `jarvis2/jarvis2_doc_index/` | Document catalog | Inventories datasets, specs, and research already produced for Jarvis |
| `jarvis2/jarvis2_doc_index/README.md` | Index instructions | How to register new documents plus metadata expectations |
| `jarvis2/jarvis_future_designs/` | Future-state concepts | Architectural sketches, integration strategies, permission models |
| `jarvis2/jarvis_future_designs/README.md` | Usage guide | Rules for drafting design artifacts and linking back to sources |

Add new subfolders as the project evolves and update this table so Copilot agents can quickly locate relevant intelligence.
