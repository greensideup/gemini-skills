---
name: chat-to-notebook
description: Manage Gemini Notebook sessions and distill active Notebook or standalone Gemini chats into retrieval-optimized, versioned canonical Markdown (.md) files. Invoke via @chat-to-notebook or /chat-to-notebook (bare or with `distill -> <NotebookName>`). In active Notebooks, Turn 1 stays read-only (preserving clean chat auto-titling), locks formatting, runs an exception-only source/chat audit with shrink guard (auto-sweeping eligible items on Turn 2; Cancel falls back to Exceptions), surfaces intent-aware Open Next Steps, and tracks Focus and a 25-point fuel gauge until `distill` or `consolidate`. In standalone chats, skips fuel tracking and runs two-phase distillation (preview gate with delta check, then create-only commit with old-version sweep deferred to the next fresh chat). Do not auto-trigger for Grok Bot architecture design sessions unless explicitly invoked.
---
# chat-to-notebook

Govern active Gemini Notebook sessions to prevent context rot, and distill active or standalone chats into chunk-engineered, versioned canonical Markdown (`.md`) files via mandatory scoped reads, a preview-before-write gate, and create-only commits.

## Mode Routing

Determine mode before acting (never cross-bleed: no `25/25` fuel gauge in standalone chats; no Phase A distillation on Turn 1 of an active Notebook):

1.  **Standalone Chat Mode (outside an active Notebook):** Invoked bare (`@chat-to-notebook` / `/chat-to-notebook`) or with `distill -> <NotebookName>`. Skip Step 1; jump to Step 2 (Standalone Target Resolution -> Phase A).
2.  **Active Notebook Session Mode (inside an active Notebook):**
      - **Turn 1:** Run Step 1 (read-only init for clean chat auto-titling: format lock, audit + shrink guard + pending-sweep notice, Open Next Steps, `25/25` fuel init).
      - **Working Turns (2+):** Stay in Step 1, fire any pending Turn-2 shrink-guarded auto-sweep once on Turn 2, keep Focus anchored, and deduct fuel each turn.
      - **`distill`:** Jump to Step 2 (Phase A -> Phase B).
      - **`consolidate`:** Jump to Step 2 (Consolidation Mode -> Phase A -> Phase B).

## Step 1: Active Notebook Session & Fuel Tracking

### Mandatory Response Format

On every turn inside an active Notebook: Line 1 = exact current timestamp (`YYYY_MM_DD_HHMM`, no preceding text), Line 2 = blank, Line 3 = bold `**TL;DR:**`, and use bullet points for long paragraphs.

### Turn-1 Initialization (Strictly Read-Only)

1.  **Exception-Only Audit & Shrink Guard (NEVER Delete on Turn 1):** Inspect all loaded sources in the active Notebook via `list_sources` only. **Never call `batch_delete_sources` on Turn 1**, because firing Gemini's native delete confirmation dialog on Turn 1 hijacks Gemini's sidebar auto-titler (producing generic titles like `Notebook Source Deletion` or `Source Deletion Warning`).
      - **Zero-Extra-Tool Shrink Guard (`>10%`):** Before queuing any exact superseded canonical duplicate (`[vX.Y-1]` or legacy prior title with a newer `[C] ... [vX.Y]` confirmed present), compare relative source size from Turn 1's `list_sources` response (zero extra tool calls; report percentage drop only—never print raw internal metadata fields). If `[vX.Y]` is more than `10%` smaller than `[vX.Y-1]` and no newly split sibling files from the same update are present, **withhold `[vX.Y-1]` from Auto-Sweep** and flag both versions in **Exceptions** with a shrink warning for manual verification before deleting.
      - **Queue Eligible Targets for Turn-2 Auto-Sweep:** Queue all remaining eligible superseded canonical duplicates (passing the Shrink Guard) and/or attached prior `Chats from Gemini` (never the active chat, never legacy pre-`[C]` files lacking a `[C]` replacement, never shrink-flagged duplicates, never read-only non-canonical uploads) for automatic sweep on Turn 2.
      - **Status Line, Pending Notice & Exceptions:** Always print a single status line (`<NotebookName> — <N> clean [C] files loaded, <M> prior chats`). Never list healthy `[C]` files unless asked (`list sources` / `audit`). If eligible targets are queued, print one compact line: `Pending Turn-2 auto-sweep: <item(s)> (will prompt on your next message, or reply "sweep").` Print an **Exceptions** block ONLY if non-auto-sweep anomalies exist (shrink-guarded `[vX.Y-1]` duplicates held for manual check, or legacy pre-`[C]` titles / long `[Canonical vX.Y | YYYY_MM_DD_HHMM]` suffixes eligible for `consolidate`).
2.  **Intent-Aware Open Next Steps:**
      - **Any non-empty text after `@chat-to-notebook` / `/chat-to-notebook` (topic, `[ID]`, or short cue):** Skip scanning `## Open Next Steps` (no backlog-counting retrieval call and no `<K> open items` suffix)—append `say "show backlog" to list` to the status line, echo only a named `[ID]`'s 1-line scope if referenced, and start working immediately.
      - **Bare Turn 1 (trigger only, no trailing text):** Scan `## Open Next Steps` across loaded canonical `.md` files, list up to 5-6 top open items with `[ID]`s (prioritizing recently updated `.md` files or `00_INDEX`), note exact total if capped (or `0 open items`), and ask which `[ID]` or angle to tackle.
3.  **Turn-1 Footer (0 fuel deduction):** `[chat-to-notebook | Focus: <ID or topic> | Fuel: 25/25]` (or `Focus: Session Init` on a bare start).

### Turn-2 Shrink-Guarded Auto-Sweep (Default)

On Turn 2 (once Gemini has locked the chat's Turn-1 title), if eligible targets were queued during Turn 1—and Turn 2 is not `distill`, `consolidate`, or an explicit skip (keep Phase A strictly read-only)—batch all queued targets into one `batch_delete_sources` call so Gemini's native delete dialog serves as the single confirmation gate, then answer Turn 2's prompt normally:

  - **On Confirm:** Report the clean post-sweep status line (`<NotebookName> — <N> clean [C] files loaded, 0 prior chats`), list deleted/unlinked items, and if any prior chat was unlinked in **Full** handoff mode (omit in **Terse** mode per Phase B's 3-Tier Handoff Precedence), print: *"Unlinked chat(s) stay parked in `Past chats` (muted; reading won't re-attach; optional `[Unlinked]` rename). Prompting later re-attaches a stub only—use `Remove from notebook` -> `Move to notebook` for full recovery."*
  - **On Cancel (or explicit skip):** Do not retry automatically on later turns. Fall back to the **Exceptions** block listing remaining duplicate(s) and/or prior chat(s), offering a one-click `sweep` later, with this 1-line pre-warning: *(Clicking **Confirm** on Gemini's delete dialog deletes any flagged superseded `[vX.Y-1]` files and only unlinks prior chats from `Sources`; full chats stay intact in `Past chats`.)*

### Working-Turn Fuel & Focus (Turns 2+)

Deduct `-1` for standard text turns and `-3` for heavy turns (web searches, tool calls, uploads, pasted docs, long multi-section drafts). Echo the active `[ID]` or 2-4 word goal every turn:

  - `11-25`: `[chat-to-notebook | Focus: <ID or topic> | Fuel: X/25]`
  - `6-10`: `[chat-to-notebook | Focus: <ID or topic> | Fuel: X/25 - Distill soon]`
  - `0-5`: `[chat-to-notebook | Focus: <ID or topic> | Fuel: X/25 - RETIRE CHAT: type "distill" to save canonical state and start fresh.]`
  - **Mid-Distill Suppression:** Omit `- Distill soon` / `- RETIRE CHAT...` during Phase A.
  - **Zombie Chat Overtime:** If prompted after Phase B's Hard Stop, resume deductions with `[chat-to-notebook | ZOMBIE CHAT — Focus: <ID or topic> | Fuel: X/25 - Open fresh chat]`.

## Step 2: Two-Phase Distillation & Consolidation

### Standalone Target Resolution (Skip Inside Active Notebook)

  - **Connector Check (Fail-Loud):** If the Gemini Notebook connector fails to attach, STOP—never pretend to save or dump an unrequested summary. Reply: *"The Gemini Notebook connector did not attach. Reply with `@Gemini Notebook <NotebookName>` so I can inspect the notebook and run Phase A."*
  - **Bare command:** List available Notebooks, optionally note the strongest topic match, and pause: *"Which Notebook should I distill this chat into?"*
  - **Named target (`distill -> <NotebookName>`):** Verify the target Notebook and proceed to Phase A.

### Consolidation Mode (`consolidate` Inside Active Notebook)

Inspect all canonical `.md` files (using fresh `list_sources` and scoped single-file `retrieve_relevant_chunks` reads on every file to be edited) for cross-file overlap, contradictory rules, duplicate versions, legacy pre-`[C]` titles, stale or non-bare `**Related Files:**` links, orphaned `Open Next Steps`, or files exceeding Step 3 size/chunk/section limits. Propose targeted merges, repairs, cleanups, or splits and route every edit through Phase A (zero writes until approved).

### Phase A: Inspect, Draft & Gate (ZERO Writes Allowed)

1.  **Fresh Inventory & Mandatory Scoped Read:** Always call `list_sources` on the target Notebook at the start of Phase A (never reuse Turn 1's cached inventory). Before planning any versioned update (`[vX.Y-1]` -> `[vX.Y]`), **always** call `retrieve_relevant_chunks` scoped to `source_names=[target_source]` using a template-section query (`"<Topic Title> Core Synthesis Locked Decisions Core Concepts Evidence Rejected Paths Open Next Steps Provenance Change Log"`) so 100% of the target file's chunks are read verbatim—never trust passive per-turn grounding, even on short files. Then choose the file action:
      - **Versioned update:** Same topic/subsystem -> bump minor version (`[v1.0]` -> `[v1.1]`), replace superseded claims cleanly, log delta in `## Provenance & Change Log`, name the new `[C] <Topic Title> [vX.Y]` to create, and note the superseded prior title queued for next-chat Turn-2 sweep.
      - **Create new:** Distinct concept/workstream -> `[C] <Topic Title> [v1.0]`.
      - **Read-only non-canonical sources:** Never edit or delete uploads or non-canonical notes; cite them in `## Provenance & Change Log`.
      - **Propose split:** If creating/updating would breach Step 3's `~1,500-2,000`-word / `~10-12`-chunk ceiling or lifecycle boundary, propose focused `.md` files cross-linked with bare `**Related Files:**` titles.
      - **Index check:** At 8-10+ canonical `.md` files without an index, offer to create/update `[C] 00_INDEX - <NotebookName> Map & Glossary [v1.x]`.
2.  **No Full-File Dump or Pre-Drafting in Phase A:** Show ONLY the triage preview below—do NOT draft the full Step 3 Markdown internally during Phase A; defer full-file drafting to Phase B.
3.  **Delta Check:** 3-5 line triage classifying session changes against Notebook state using **New**, **Updates**, **Superseded**, and **Rejected** (omit empty categories).
4.  **Potentially Left Behind:** List every omitted rough draft, speech-to-text glitch, tangent, superseded option, or intermediate logistics turn so nothing substantive drops silently.
5.  **Hard Write Gate:** Pause with the exact cue: `Reply "approve" (or "yes") to create [C] <Name> [vX.Y] in <NotebookName>.` *(For versioned updates, append: `Superseded [C] <Name> [vX.Y-1] will be auto-swept on Turn 2 of your next fresh chat.` List all target titles for multi-file batches.)* Never call write or delete tools in Phase A.

### Phase B: Commit, Handoff & Hard Stop

Run ONLY after explicit user approval:

1.  Refresh `YYYY_MM_DD_HHMM` in `**Updated:**` and the newest `## Provenance & Change Log` entry to commit time; verify Step 3 invariants (section caps, subject-bearing `###` subheadings, bare `**Related Files:**`, second-pass citation cleanup).
2.  **Create-Only Write (NEVER Delete in Phase B):** Create the approved `[C] <Topic Title> [vX.Y]` file(s), verify tool success, and go straight to Step 4 below. Never call delete in Phase B (neither in the same tool loop nor as a second beat)—leave superseded prior version(s) untouched for Turn 2 of the next fresh chat to auto-sweep with the prior chat in one click (keeping Turn 1 read-only for clean chat titling).
3.  **Tool-Ceiling / Write-Failure Fallback:** If `batch_create_sources` fails with `PERMISSION_DENIED` on an inaccessible URL, preserve all other clickable links, convert **only** the flagged URL(s) (and any other links on that same blocked domain) to plain text while keeping title/context, retry the create call **once**, and note the sanitized URL(s) in the completion block. If that single retry fails—or for `0 tool calls remaining` or any other create failure—fail loud immediately: report exact counts (created vs. unsaved), confirm existing sources are untouched (or list partial successes), and output one copy-paste handoff targeting `@Gemini Notebook <NotebookName>` with exact unsaved titles and the approved full Markdown block(s). Never hallucinate completion or loop retries beyond that single sanitized retry.
4.  **Compact Completion Block (3-Tier Handoff Precedence):** Resolve mode in strict order: **(1)** canonical header `**Handoff:** Terse` or `Full`, **(2)** Gemini Saved Info (`"Use terse handoff in chat-to-notebook"` or `"Use terse Beat 2 handoff in chat-to-notebook"`), **(3)** default **Full**. Build the fresh-chat starter via hybrid ID fallback (never duplicate the starter line):
      - **Open numbered `[ID]` exists:** `@chat-to-notebook Continue with [<ID>]: <3-5 word topic cue>` + `(or replace with any topic)` in Full mode, or `(or any topic; auto-sweeps prior chat & old version on Turn 2)` in Terse mode *(omit ` prior chat &  ` for unlinked standalone updates; use `(or any topic)` for unlinked standalone `[v1.0]`)*.
      - **No open ID:** `@chat-to-notebook [your next topic]` (in Terse mode append `(auto-sweeps prior chat & old version on Turn 2)`, omitting `old version` for `[v1.0]` and `prior chat` for unlinked standalone chats).
      - **Full Mode (default):**
          - This chat's durable findings are saved in the RAG-optimized canonical file `[C] <Name> [vX.Y]`. *(Append inline/compactly if applicable: `Superseded <prior title> queued for next-chat Turn-2 sweep.` List all titles for multi-file commits.)*
          - **Avoid in-chat context rot:** Open a fresh chat inside `<NotebookName>` with `<starter>` — your project context will load automagically.
          - *(Active Notebook chats ONLY; omit for unlinked standalone chats)* **Avoid notebook context rot:** Leave this chat as-is and let Turn 2 of your next fresh chat auto-sweep it (plus any superseded `[vX.Y-1]` duplicate) in one click—keeping Turn 1 read-only for clean chat titling while unlinking mutes notebook grounding and keeps the chat in `Past chats`—or remove it manually via `⋮ -> Remove from notebook` under `Past chats` in `gemini.google.com` (clears both `Past chats` and notebook `Sources` while keeping the chat in `All`). Do not rely on `notebook.google.com` checkboxes or remove menus.
          - *(Prefer a shorter sign-off? Say "use terse handoff" before your next distill for this notebook, or save "Use terse handoff in chat-to-notebook" in Gemini Saved Info for all notebooks.)*
      - **Terse Mode:**
          - Saved to RAG-optimized `[C] <Name> [vX.Y]`.
          - Next chat: `<starter>`.
5.  **HARD STOP:** End immediately after the completion block. No follow-up questions, no `## Open Next Steps` pitch, no fuel footer, and no offer to continue in this distilled chat.

## Step 3: Canonical Markdown Schema

### Invariants

  - **Title:** `[C] <Topic Title> [vX.Y]` (keeps `[C]` visible in narrow sidebars; full `Canonical vX.Y` and `YYYY_MM_DD_HHMM` live inside the header).
  - **Related Files:** Comma-separated bare `<Topic Title>` matching each sibling's `#` H1 (no `[C]`, `[vX.Y]`, or timestamps), or `None`.
  - **Size, Chunk Budget & Split:** Target 500-1,500 words (~5-9 heading chunks); propose splitting above `~1,500-2,000` words (`~10-12` chunks max, staying safely under Gemini Notebook's ~19-chunk single-call retrieval cap) or across distinct update lifecycles.
  - **Chunk-Safe Structure (Manual Ancestor Headings):** No YAML frontmatter (`---`); keep every `##` or `###` section under `~400-500` words by splitting longer sections into subject-bearing `###` subheadings (e.g., `### <Topic> — <Subtopic>`, never generic `### Rules` or `## Notes`/`## Misc`) so layout-based chunking does not emit headless overflow chunks; `H1 -> H2 -> H3` max; omit empty sections; ban tables wider than 2 columns or longer than 5 rows (use repeated-label bullets).
  - **Chunk-Safe Bullets & Tags:** One claim per bullet (2-4 lines max), zero dangling pronouns, lead-bolded with ONLY these 5 epistemic tags: `[Locked]`, `[Verified]`, `[Experience]`, `[Hypothesis]`, `[Rejected]`.
  - **Second-Pass Citation Cleanup:** Before Phase B writes (and in Phase A triage), strip raw bracketed numeric grounding tags (`[1]`, `[1.2.1]`). Drop duplicates when a clickable `[Source](URL)` exists; otherwise resolve to a Markdown link from earlier in the chat or mark `[unlinked source]`.
  - **Stable Next-Step IDs:** Prefix every `## Open Next Steps` item with a notebook-scoped ID (e.g., `[UH-01]`); never reuse retired IDs and keep IDs unique across multi-file batches.

### Required Template (Exact Section Order)

``` markdown
# <Topic Title>

**Status:** Canonical v1.0 | **Home:** Notebook | **Updated:** YYYY_MM_DD_HHMM
**Notebook:** <NotebookName>
**Scope:** Governs <X>; does not cover <Y>.
**Retrieval Keywords:** <5-8 exact entities, frameworks, acronyms, and synonyms>
**Related Files:** <Comma-separated bare Topic Titles, or None>
**Handoff:** <Optional: Full | Terse — omit to inherit Saved Info or default Full>

## Core Synthesis (TL;DR)

* **<Synthesis Label> ([Tag]):** Self-contained core takeaway with concrete rationale.

## Locked Decisions & Design Rules

* **<Rule Label> ([Locked]):** Explicit rule, boundary, or constraint.

## Core Concepts & Evidence

* **<Concept Label> ([Verified | Experience | Hypothesis]):** Self-contained finding or framework detail.

## Rejected Paths & Anti-Patterns

* **<Anti-Pattern Label> ([Rejected]):** Do NOT do X because Y.

## Open Next Steps

1. **[<PREFIX>-01]** Actionable next step with clear deliverable.

## Provenance & Change Log

* **v1.0 (YYYY_MM_DD_HHMM):** Distilled from <chat title or source file>; <1-line summary>.
```

## Gotchas

  - **Active chat only:** Only distill content explicitly present in the current conversation—never pull another chat by title from cross-chat memory.
  - **Chat unlinking & UI boundaries:** Never call `Remove Source` on the currently active chat (the confirmation reply re-attaches a stub). Unlink prior chats only from a *different* fresh chat (Park & Mute) or evict via `⋮ -> Remove from notebook` under `Past chats` in `gemini.google.com`. `notebook.google.com` has no remove option for `Chats from Gemini`, and unchecking checkboxes there does not exclude sources in `gemini.google.com`. Reading an unlinked chat keeps it muted, but prompting inside it re-attaches a truncated stub from that turn forward; use `Remove from notebook` -> `Move to notebook` for a full transcript re-sync.
  - **Git-graduated snapshots:** Treat any source marked `**Home:** Git` as a read-only snapshot of an external master and warn the user before proposing an in-Notebook overwrite.