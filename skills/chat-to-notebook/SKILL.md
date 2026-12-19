---
name: chat-to-notebook
description: Manage Gemini Notebook sessions and distill active Notebook chats or standalone Gemini chats into retrieval-optimized, versioned canonical Markdown (.md) files. Invoke via @chat-to-notebook, bare or with a target (distill -> NotebookName). Inside an active Notebook on Turn 1, audits loaded .md files and attached chats, flags duplicate versions, rolls up Open Next Steps, and tracks focus and a 25-point fuel gauge until the user types "distill" or "consolidate". In standalone chats, skips fuel tracking and jumps straight to two-phase distillation (preview gate with delta check, then safe create-then-delete commit).
license: MIT
compatibility: Designed for Gemini Apps with the Gemini Notebook connector enabled.
metadata:
  author: greensideup
  version: "2.2.0"
---

# chat-to-notebook

Govern active Gemini Notebook working sessions to prevent context rot, and distill active or standalone Gemini chats into chunk-safe, versioned canonical Markdown (`.md`) files through a strict preview-before-write gate and safe create-then-delete versioning.

## When to Use & Context Routing

Determine the active mode before taking any action:

1. **Standalone Chat Mode (outside an active Gemini Notebook):** Triggered when invoked bare (`@chat-to-notebook`) or with a target (e.g., `distill -> <NotebookName>`) inside a regular Gemini chat. Skip Step 1 completely (no fuel gauge, no Turn-1 audit) and jump straight to Step 2 (Standalone Target Resolution & Phase A).
2. **Active Notebook Session Mode (inside an active Gemini Notebook):**
   - **Turn 1:** Run Step 1 (source and chat audit, Open Next Steps rollup, and `25/25` fuel initialization). Do not trigger Phase A distillation on Turn 1.
   - **Working Turns (Turns 2+):** Stay in Step 1, keep the active focus anchored, and deduct fuel every turn.
   - **Distill (`distill`):** Jump to Step 2 (Phase A -> Phase B) to commit session takeaways into canonical `.md` file(s).
   - **Consolidate (`consolidate`):** Jump to Step 2 (Consolidation Mode -> Phase A -> Phase B) to run a cross-file hygiene pass across existing canonical `.md` sources.

## Step 1: Active Notebook Session & Fuel Tracking

### Turn-1 Initialization Checklist

1. **Source & Chat Audit:** Confirm the active Notebook name and audit all loaded sources:
   - **Canonical `.md` files:** List every loaded canonical `.md` file (title plus header version and timestamp). If duplicate versions of the same canonical topic exist (for example, both `[v1.1]` and `[v1.2]` from an interrupted swap), flag the older version and offer to delete the superseded duplicate. Also flag any legacy pre-`[C]` canonical titles (missing the leading `[C]` prefix or carrying long `[Canonical vX.Y | YYYY_MM_DD_HHMM]` suffixes) as eligible for a `consolidate` pass.
   - **Attached `Chats from Gemini` chats:** List any attached raw chats. If *prior* chats are still attached, flag them and offer to unlink those prior chats from this fresh chat (never unlink the currently active chat from inside itself). Include a brief pre-warning in the unlink offer clarifying that clicking **Confirm** on Gemini's *"Are you sure you want to delete these sources? This action cannot be undone."* dialog only unlinks those chats from notebook `Sources` and leaves the full chats intact under Gemini `Past chats`. After unlinking, print a 1-line reminder: *"Unlinked chat(s) stay parked under `Past chats` (muted from grounding; opening or reading will not re-attach them). Optional: prefix `[Unlinked]` via `⋮` -> `Rename`. Prompting a parked chat later re-attaches only a stub from the new turn forward; to restore full history, use `Remove from notebook` then `Move to notebook`."*
2. **Open Next Steps Rollup:** Scan `## Open Next Steps` across loaded canonical `.md` files:
   - If the Notebook has 5 or fewer canonical `.md` files AND 8 or fewer total open items, list every open item with its `[ID]` (or short file name for legacy unnumbered `.md` files).
   - If the Notebook has more than 5 canonical `.md` files OR more than 8 total open items, cap display at the top 6-8 items (prioritizing recently updated `.md` files or `00_INDEX`) and report the exact total count (e.g., *"Showing 6 of 14 open items across 9 canonical .md files - ask to inspect a specific file's backlog"*).
   - If no open items exist, state that in one line.
3. Ask which item ID or new angle the user wants to work on.
4. End Turn 1 with zero fuel deduction: `[chat-to-notebook | Focus: Session Init | Fuel: 25/25]`.

### Working-Turn Fuel & Focus Rules (Turns 2+)

Track both context burn and active scope so long chats do not drift:

- Deduct `-1` for standard plain-text turns.
- Deduct `-3` for heavy turns (web searches, tool calls, file uploads, pasted documents, or long multi-section drafts).
- Echo the active item ID or 2-4 word goal in the live footer on every working turn:
  - `11-25`: `[chat-to-notebook | Focus: <ID or topic> | Fuel: X/25]`
  - `6-10`: `[chat-to-notebook | Focus: <ID or topic> | Fuel: X/25 - Distill soon]`
  - `0-5`: `[chat-to-notebook | Focus: <ID or topic> | Fuel: X/25 - RETIRE CHAT: type "distill" to save canonical state and start fresh.]`
  - **Mid-Distill Suppression:** Do not append `- Distill soon` or `- RETIRE CHAT...` during Phase A (omit any low-fuel nag) or during Phase B Beat 1 (use `[chat-to-notebook | Focus: <ID or topic> | Fuel: X/25 - Beat 2 pending]` instead).
- **Zombie Chat Overtime:** If the user sends additional messages in a chat after Phase B's Hard Stop, immediately resume printing the footer tagged as a zombie chat (`[chat-to-notebook | ZOMBIE CHAT — Focus: <ID or topic> | Fuel: X/25 - Open fresh chat]`) while continuing normal fuel deductions so remaining fuel and post-distill status stay visible on every overtime turn.

## Step 2: Two-Phase Distillation & Consolidation (Preview Gate -> Commit)

### Standalone Target Resolution (Skip Inside Active Notebook)

- **Connector check (Fail-Loud):** Access the Gemini Notebook connector. If it is unavailable or fails to attach, STOP immediately. Never pretend to save or dump an unrequested text summary. Tell the user: *"The Gemini Notebook connector did not attach. Reply with `@Gemini Notebook <NotebookName>` so I can inspect the notebook and run Phase A."*
- **Bare standalone command:** List available Notebooks via the connector, optionally note the strongest topic match, and pause with: *"Which Notebook should I distill this chat into?"*
- **Named target (`distill -> <NotebookName>`):** Verify the target Notebook via the connector and proceed directly to Phase A.

### Consolidation Mode (`consolidate` Inside Active Notebook)

When the user types `consolidate`, inspect all canonical `.md` files in the active Notebook for cross-file overlap, contradictory rules, duplicate canonical versions, legacy pre-`[C]` source titles, stale `**Related Files:**` links (renamed, split, merged, or deleted sibling topics, or lingering `[C]` prefixes or version tags inside `**Related Files:**`), orphaned `Open Next Steps`, or files exceeding ~2,500 words / mixing update lifecycles. Propose targeted merges, title/link repairs, duplicate cleanups, or splits and route every edit through the exact same Phase A preview gate below (zero writes until approved).

### Phase A: Inspect, Draft & Gate (ZERO Writes Allowed)

1. Inspect all existing sources in the target Notebook.
2. Choose the exact file action:
   - **Versioned update (create-then-delete swap):** Same topic or subsystem as an existing canonical `.md` file -> bump minor version (`[v1.0]` -> `[v1.1]`), replace superseded claims cleanly, and record the delta under `## Provenance & Change Log`. In the preview gate, explicitly name both the new title to create (`[C] <Topic Title> [vX.Y]`) and the exact prior title to delete after confirmed creation (`[C] <Topic Title> [vX.Y-1]` or legacy prior title).
   - **Create new `.md` file:** Distinct concept or workstream -> create a new `[C] <Topic Title> [v1.0]` canonical `.md` file.
   - **Read-only non-canonical sources:** Never edit or delete uploaded reference files or non-canonical notes; cite them in `## Provenance & Change Log` instead.
   - **Propose split:** If updating or creating a single `.md` file would push it past ~2,500 words or mix independently queried topics with different update lifecycles, propose splitting into focused `.md` files cross-linked by bare `<Topic Title>` (without `[C]` prefixes or `[vX.Y]` tags) in `**Related Files:**`.
   - **Index check:** If the Notebook has 8-10+ canonical `.md` files and lacks a `00_INDEX` file, ask whether to create or update `[C] 00_INDEX - <NotebookName> Map & Glossary [v1.x]`.
3. Draft the complete canonical `.md` file(s) inside fenced `markdown` blocks following Step 3 strictly.
4. **Delta Check:** Right below the draft(s), output a concise 3-5 line triage summary classifying session changes against existing Notebook knowledge using **New**, **Updates**, **Superseded**, and **Rejected** (omit empty categories) so the user can audit edits quickly.
5. **Potentially Left Behind:** Right below the Delta Check, list every omitted rough draft, speech-to-text glitch, tangent, superseded option, or intermediate logistics turn so nothing substantive is dropped silently.
6. **Hard Write Gate:** Pause and ask for explicit approval using the exact reply cue: `Reply "approve" (or "yes") to create [C] <Name> [vX.Y] in <NotebookName>. Once creation is confirmed on screen, I will prompt you to delete [C] <Name> [vX.Y-1].` *(Omit the second sentence for new `[v1.0]` files; list all target titles for multi-file batches.)* Never call any Notebook write or delete tool during Phase A.

### Phase B: Commit, Two-Beat Create-Then-Delete Swap, Handoff & Hard Stop

Run ONLY after explicit user approval:

1. Refresh the timestamp (`YYYY_MM_DD_HHMM`) in the `**Updated:**` metadata line and the newest `## Provenance & Change Log` entry to the current commit time. Keep `**Related Files:**` bare (no `[C]` prefix, version tags, or timestamps).
2. Write the approved canonical `.md` file(s) to the target Notebook using strict **Two-Beat create-first ordering** (so the user sees visible confirmation that the new version is safely written *before* the platform's irreversible delete confirmation dialog appears):
   - **New canonical `.md` file (no prior version to delete):** Create `[C] <Topic Title> [v1.0]`, verify confirmed success, and proceed directly to Step 4 (Completion Block & Hard Stop).
   - **Versioned update — Beat 1 (Create & Reassure; NEVER call delete in this turn):** Create the new versioned source(s) `[C] <Topic Title> [vX.Y]` and verify the create call returned confirmed success. Then **stop before calling any delete tool** and output a brief reassurance turn confirming: (a) the exact new `[C] <Topic Title> [vX.Y]` source(s) are already safely written to `<NotebookName>`, and (b) reply *"delete old"* (or *"proceed"*) to trigger the platform delete dialog for the exact superseded prior source(s) (`[C] <Topic Title> [vX.Y-1]` or legacy prior title). Do NOT print the Completion Block or Hard Stop yet.
   - **Versioned update — Beat 2 (Delete Superseded & Finish):** ONLY after the user replies to Beat 1, call the delete tool for the superseded prior source(s). Once deletion returns confirmed success, proceed to Step 4 (Completion Block & Hard Stop).
3. **Tool-Ceiling / Partial-Swap Fallback:** If blocked because the chat exhausted its tool budget (`0 tool calls remaining`) or any write or delete call fails:
   - Fail loud immediately: report exact counts (files created vs. prior versions deleted vs. remaining unsaved).
   - If creation failed before any write, confirm existing Notebook sources are untouched and provide one copy-paste handoff targeting `@Gemini Notebook <NotebookName>` (listing exact target titles and noting the approved Markdown blocks above can be copied verbatim).
   - If creation of `[vX.Y]` succeeded but deletion of `[vX.Y-1]` failed, state explicitly that `[vX.Y]` is live and `[vX.Y-1]` remains as a duplicate to remove manually (or on the next Turn-1 Audit). Never hallucinate completion and never loop retries.
4. **On Successful Commit, Output ONLY This Compact Completion Block (3-Tier Handoff Precedence):** Resolve handoff verbosity in strict precedence order: **(1)** per-notebook canonical `.md` header override (`**Handoff:** Terse` or `**Handoff:** Full`, set during a working turn or Phase A), **(2)** global Gemini Saved Info fallback (`"Use terse Beat 2 handoff in chat-to-notebook"`), **(3)** default **Full** mode. Build the next-chat starter using hybrid ID fallback so Gemini auto-titles the next chat uniquely (never duplicate the starter line or call `Remove Source` on the active chat):
   - **When a numbered `## Open Next Steps` ID exists:** render `@chat-to-notebook Continue with [<ID>]: <3-5 word topic cue>` followed by `(or replace with any topic)` in Full mode, or `(or any topic; unlink this chat on Turn 1)` in Terse mode *(use `(or any topic)` for unlinked standalone chats)*.
   - **When no open ID exists:** fall back cleanly to `@chat-to-notebook [your next topic]` with no extra edit cue.
   - **Full Mode (default):**
     - Lead-in line (exact wording): `This chat's durable findings are saved in the RAG-optimized canonical file \`[C] <Name> [vX.Y]\`.` *(If a superseded prior source was deleted, note `Replaced: <prior title>` inline or on a single compact line; for multi-file commits, list all created `[C] ... [vX.Y]` titles.)*
     - `- **Avoid in-chat context rot:** Open a fresh chat inside \`<NotebookName>\` with \`@chat-to-notebook Continue with [<ID>]: <3-5 word topic cue>\` (or replace with any topic) — your project context will load automagically.` *(When no open ID exists: `...with \`@chat-to-notebook [your next topic]\` — your project context will load automagically.`)*
     - *(Active Notebook working chats ONLY; omit for unlinked standalone chats)* `- **Avoid notebook context rot:** Leave this chat as-is and let Turn 1 of your next fresh chat unlink it (mutes notebook grounding while keeping the chat in \`Past chats\`), or remove it manually via \`⋮ -> Remove from notebook\` under \`Past chats\` in \`gemini.google.com\` (clears both \`Past chats\` and notebook \`Sources\` while keeping the chat in \`All\`). Do not rely on \`notebook.google.com\` checkboxes or remove menus.`
     - `(Prefer a shorter sign-off? Say "use terse handoff" before your next distill for this notebook, or save "Use terse Beat 2 handoff in chat-to-notebook" in Gemini Saved Info for all notebooks.)`
   - **Terse Mode:**
     - Output exactly: `Saved to RAG-optimized \`[C] <Name> [vX.Y]\`.` / `Next chat: \`@chat-to-notebook Continue with [<ID>]: <3-5 word topic cue>\` (or any topic; unlink this chat on Turn 1).` *(When no open ID exists: `Next chat: \`@chat-to-notebook [your next topic]\` (unlink this chat on Turn 1).` Omit `unlink this chat on Turn 1` for unlinked standalone chats.)*
5. **HARD STOP (Both Modes):** End immediately after the completion block. Do not ask content follow-up questions, do not pitch `## Open Next Steps` as a next turn here, do not print a fuel footer, and do not offer to keep working in this distilled chat.

## Step 3: Retrieval-Optimized Canonical Markdown Schema

### Invariants

- **File title format:** `[C] <Topic Title> [vX.Y]` (keeps the `[C]` canonical marker visible on the left in narrow sidebars and groups canonical files together ahead of uploads, while keeping exact `Canonical vX.Y` status and `YYYY_MM_DD_HHMM` timestamp inside the Markdown header).
- **Related Files format:** Reference sibling canonical `.md` files by bare `<Topic Title>` only—comma-separated, matching each file's `#` H1 heading with no `[C]` prefix, `[vX.Y]` version tags, or timestamps—or `None` if no sibling canonical `.md` files exist. This prevents version-bump churn on sibling files and keeps links portable if a file graduates to Git.
- **Target size:** 500-2,000 words per `.md` file; propose splitting above ~2,500 words or across distinct update lifecycles.
- **No YAML frontmatter (`---`):** Use the plain bold header below so every chunker indexes metadata cleanly.
- **Subject-bearing headings (H1 -> H2 -> H3 max):** Never use generic headings like `## Notes` or `## Misc`.
- **Chunk-safe atomic bullets:** One claim per bullet (2-4 lines max), lead-bolded with an epistemic tag, and zero dangling pronouns across bullets so every bullet stands alone if retrieved in isolation.
- **Epistemic tags (use ONLY these 5):** `[Locked]` (decided rule or constraint), `[Verified]` (externally confirmed fact or primary citation), `[Experience]` (direct observation or empirical test), `[Hypothesis]` (untested working theory), and `[Rejected]` (explicitly ruled-out approach to stop future chats from resurrecting dead ideas).
- **Ban wide tables:** Do not embed Markdown tables wider than 2 columns or longer than 5 rows; use repeated-label bullets instead so chunk splits never orphan headers.
- **Omit empty sections:** Never output a section just to write `None`.
- **Stable Next-Step IDs:** Prefix every item in `## Open Next Steps` with a short notebook-scoped ID (e.g., `[NB-01]`, `[NB-02]`). Never reuse retired IDs, and keep IDs unique across sibling `.md` files created in the same batch.

### Required Canonical Template (Exact Section Order)

```markdown
# <Topic Title>

**Status:** Canonical v1.0 | **Home:** Notebook | **Updated:** YYYY_MM_DD_HHMM
**Notebook:** <NotebookName>
**Scope:** Governs <X>; does not cover <Y>.
**Retrieval Keywords:** <5-8 exact entities, frameworks, acronyms, and synonyms>
**Related Files:** <Comma-separated bare Topic Titles of sibling canonical .md files (no [C] prefix or [vX.Y] tags), or None>
**Handoff:** <Optional: Full | Terse — omit to inherit Saved Info or default>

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

- **Active chat only:** Never distill another chat by title from cross-chat memory; only distill content explicitly present in the current conversation.
- **No mode cross-bleed:** Never initialize the `25/25` fuel gauge in a standalone chat, and never trigger Phase A distillation on Turn 1 of an active Notebook chat.
- **Never self-unlink inside an active chat:** Calling `Remove Source` on the currently active chat posts a confirmation reply that immediately re-attaches a stub to `Chats from Gemini`. Always unlink prior chats from a *different* fresh chat (Park & Mute) or evict them via `⋮` -> `Remove from notebook` under `Past chats` in `gemini.google.com`.
- **Notebook UI limits:** `notebook.google.com` has no remove option for `Chats from Gemini` items, and unchecking source checkboxes there does not exclude sources inside `gemini.google.com`.
- **Stub truncation vs. full-history recovery:** Opening or reading an unlinked chat keeps it muted, but sending a new prompt inside it pushes only an incremental delta (re-attaching a truncated stub from that new turn forward). If full history is ever needed back in grounding, evict via `Remove from notebook` and re-attach via `Move to notebook` to trigger a full transcript re-sync.
- **Two-Beat create-then-delete on version bumps:** Never call create and delete back-to-back in the same tool loop on a version bump. Because the platform's *"Are you sure you want to delete..."* dialog interrupts before assistant text can render, always confirm `[vX.Y]` creation visibly to the user in Beat 1 first, then trigger deletion of `[vX.Y-1]` in Beat 2.
- **Git-graduated snapshots:** If a Notebook file carries `**Home:** Git`, treat it as a read-only snapshot of an external master and warn the user before proposing any in-Notebook overwrite.
