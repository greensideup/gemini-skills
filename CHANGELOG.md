# Changelog

All notable changes to public skills in `greensideup/gemini-skills` are documented in this file.

This repository follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Release tags are scoped per skill using the format `<skill-name>-v<MAJOR>.<MINOR>.<PATCH>` (for example, `notebook-distill-v2.1.0`).

---

## [Unreleased]

### Added
- Adoption-focused `README.md` with copy-paste usage examples for every `notebook-distill` mode, fuel-footer previews, Gemini Apps `More → Replace skill` update flow, macOS Safari auto-unzip note, `/` and `@` invocation guidance, plain-Markdown trust note, and repository tree.
- Lightweight evaluation suite under `skills/notebook-distill/evals/` (`trigger_queries.json`, `output_cases.json`, and `BASELINE.md`) excluded automatically from release `.zip` archives.
- Planned GitHub Actions workflow (`.github/workflows/release-zips.yml`) for automated `skills-ref validate` checks, Gemini Apps packaging hygiene verification, and per-skill release `.zip` builds.

---

## [chat-to-notebook-v2.2.1] - 2026-12-28

Hardens active Notebook session hygiene and Phase B commit resilience in `skills/chat-to-notebook/SKILL.md` with Patch #10 (strictly read-only Turn 1 + Turn-2 Shrink-Guarded Auto-Sweep) and Patch #11 (Phase B Step 3 `PERMISSION_DENIED` single-retry URL sanitization), and aligns `README.md` with the `v2.2.1` workflow.

### Changed
- **Patch #10 — Strictly Read-Only Turn 1 & Turn-2 Shrink-Guarded Auto-Sweep (`GS-26`):** Moved all `batch_delete_sources` cleanup off Turn 1 so Gemini's native delete confirmation dialog never hijacks sidebar auto-titling. Turn 1 now uses `list_sources` only, enforces a zero-extra-tool `>10%` Shrink Guard before queuing superseded `[vX.Y-1]` files and prior `Chats from Gemini`, prints a compact `Pending Turn-2 auto-sweep` notice, and batches queued targets into one confirmation prompt on Turn 2 (with Cancel falling back to Exceptions without auto-retrying).
- **Unified Option A Baseline (`GS-22`):** Standardized create-only Phase B commits (deferring old-version sweep to the next fresh chat's Turn 2), mandatory single-file scoped `retrieve_relevant_chunks` reads before versioned updates, triage-only Phase A previews (`Delta Check` + `Potentially Left Behind`), and intent-aware Turn-1 Open Next Steps (5–6 item cap on bare starts; skips backlog scanning when trailing intent is provided).

### Fixed
- **Patch #11 — Phase B Step 3 `PERMISSION_DENIED` Single-Retry URL Sanitization:** When `batch_create_sources` fails with `PERMISSION_DENIED` on an inaccessible URL, preserves all other clickable links, converts only the flagged URL(s) (and links on that same blocked domain) to plain text while keeping title/context, retries the create call once, and notes sanitized URL(s) in the completion block; any subsequent failure still fails loud with exact counts and a copy-paste handoff.
- **Markdown Tilde Formatting:** Unescaped `\~` to `~` in Step 3's chunk-budget invariant (`~5-9 heading chunks`, `~19-chunk`).

## [chat-to-notebook-v2.2.0] - 2026-12-19

Renames `notebook-distill` to `chat-to-notebook` (`skills/chat-to-notebook/SKILL.md`), hardens Notebook session management and versioning safety, standardizes `@` skill invocation, and adds a reusable offline smoke-test runbook template.

### Changed
- **Skill Rename & `@` Invocation:** Renamed `skills/notebook-distill/` to `skills/chat-to-notebook/` (`v2.2.0`), preserved the v2.1.x baseline under `skills/chat-to-notebook/evals/`, and standardized Gemini Apps skill invocations to `@chat-to-notebook` across `SKILL.md` and `README.md`.
- **Two-Beat Create-Then-Delete Versioning:** Replaced in-place updates with Beat 1 (create `[C] <Topic Title> [vX.Y]` and visibly confirm) followed by Beat 2 (prompt before deleting superseded `[vX.Y-1]`).
- **Canonical Schema & Sidebar Hygiene:** Adopted `[C] <Topic Title> [vX.Y]` titles, bare `<Topic Title>` links in `**Related Files:**`, optional `**Handoff:**` header overrides, `**Home:**` read-only snapshot checks, and Phase A `Delta Check` triage summaries.
- **Session Focus, Park & Mute Unlinking & 3-Tier Handoff:** Added Focus anchoring, Mid-Distill Suppression, Zombie Chat Overtime footers, Turn-1 prior-chat unlinking guidance, and Full/Terse Beat 2 handoff precedence.

### Added
- **Consolidation Mode (`consolidate`):** Cross-file hygiene pass for duplicate versions, legacy pre-`[C]` titles, stale `**Related Files:**` links, orphaned Next Steps, and oversized files, gated through Phase A.
- **Live Smoke Test Runbook (STR) Template:** Added zero-dependency, config-driven `templates/live-smoke-test-runbook.html` with versioned `localStorage` persistence, filtering, inline notes, and Markdown report export.

---

## [notebook-distill-v2.1.1] - 2026-12-18

Patch release hardening Phase B commits in `skills/notebook-distill/SKILL.md` against duplicate Notebook source writes observed during standalone smoke testing of `v2.1.0`.

### Fixed
- **Phase B Exactly-Once Write Guardrail:** Strengthened Step 2 → Phase B (item 2) and Gotchas to enforce strictly one write tool call per approved `.md` file—forbidding parallel or duplicate create/update calls for the same file and prohibiting blind retries without first re-reading the target Notebook's source list to confirm whether the file already landed.
- **Post-Write Source Count & Duplicate Check:** Added an immediate post-write verification step comparing the Notebook source count against the approved file count and explicitly reporting any connector-created duplicate source (identical title/timestamp) in the completion block so the user can remove the extra copy.

## [notebook-distill-v2.1.0] - 2026-12-17

First public release of `notebook-distill` packaged under the open [Agent Skills Specification](https://agentskills.io/specification) (`skills/notebook-distill/SKILL.md`, MIT license).

### Added
- **Dual-Mode Context Routing:** Clean separation between Active Notebook Session Mode (Turn-1 audit + working turns + end-of-session `distill`) and Standalone Chat Mode (skips Step 1 completely and jumps straight to target resolution and Phase A).
- **Turn-1 Source Audit & Scaled Open Next Steps Rollup:** Audits all loaded canonical `.md` files and notes raw `Chats from Gemini` attachments; lists all open items when a notebook has 5 or fewer canonical `.md` files and 8 or fewer items, and caps display at 6–8 prioritized items with an exact total count above that threshold.
- **25-Point Context Fuel Gauge:** Initializes at `[Notebook-Distill | Fuel: 25/25]` on Turn 1, deducts `-1` for standard turns and `-3` for heavy turns, and escalates warning footers at `6–10` (`Distill soon`) and `0–5` (`RETIRE CHAT`).
- **Two-Phase Distillation with Hard Write Gate:**
  - **Phase A (Zero Writes):** Inspects existing target Notebook sources, chooses update-in-place / create-new / split / `00_INDEX` creation, drafts complete canonical `.md` block(s), appends a `Potentially Left Behind` audit section, and pauses for explicit user approval.
  - **Phase B (Commit & Hard Stop):** Refreshes `YYYY_MM_DD_HHMM` timestamps across titles, `**Updated:**` lines, and newly created `**Related Files:**` cross-links; writes approved `.md` files; outputs a compact completion block; prompts to unlink *only the current working chat* when inside an active Notebook (skipping the unlink question for standalone chats); and executes a hard stop with no unsolicited follow-ups.
- **Fail-Loud Guardrails:** Halts immediately on missing Gemini Notebook connectors (`@Gemini Notebook <NotebookName>` prompt) and on Phase B session tool ceilings or write failures (reporting exact `X of N written` counts and providing a single copy-paste fresh-chat handoff).
- **Retrieval-Optimized Canonical Markdown Schema:** Standardizes `<Topic Title> [Canonical vX.Y | YYYY_MM_DD_HHMM]` titles, a 5-line plain-bold metadata header (no YAML frontmatter inside distilled `.md` files), subject-bearing headings (`H1`–`H3`), chunk-safe atomic bullets without dangling pronouns, a strict 5-tag epistemic vocabulary (`[Locked]`, `[Verified]`, `[Experience]`, `[Hypothesis]`, `[Rejected]`), stable notebook-scoped next-step IDs, and a ban on wide tables.
