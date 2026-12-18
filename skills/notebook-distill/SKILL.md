---
name: notebook-distill
description: "Manage Gemini Notebook sessions and distill either active Notebook chats or standalone Gemini chats into retrieval-optimized, versioned canonical Markdown (.md) files. Invoke bare (@notebook-distill) or with a target (distill -> NotebookName). In active Notebook chats on Turn 1, audits loaded .md files, rolls up Open Next Steps, and tracks a 25-point context fuel gauge until the user types 'distill'. In standalone chats, skips fuel tracking and jumps straight to two-phase distillation (preview gate, then write)."
license: MIT
compatibility: "Designed for Google Gemini Apps (web) with Gemini Notebooks."
metadata:
  version: "2.1.1"
  author: "Larry Sorrell"
---

# Notebook Distill (v2.1.1)

## When to Use & Context Routing
Determine which mode you are in before doing anything else:

1. **Standalone Chat Mode (not inside an active Gemini Notebook):**
   * Triggered when the user invokes `@notebook-distill` bare or with a target (e.g., `distill -> <NotebookName>`) inside a regular Gemini chat.
   * **Skip Step 1 completely.** Do NOT initialize a `25/25` fuel gauge or list Open Next Steps. Jump straight to **Step 2 (Target Resolution & Phase A)**.
2. **Active Notebook Session Mode (inside an active Gemini Notebook):**
   * **Turn 1 (`@notebook-distill`):** Run **Step 1** (source audit, Open Next Steps rollup, and `25/25` fuel initialization). Do NOT trigger Phase A distillation on Turn 1.
   * **Working Turns (Turns 2+):** Stay in **Step 1**—deduct fuel on every turn and append the live fuel footer.
   * **End-of-Session (`distill`):** Jump to **Step 2 (Phase A → Phase B)** when the user types `distill`.

---

## Step 1: Active Notebook Session & Fuel Tracking

### Turn-1 Initialization Checklist
1. Confirm the active Notebook name and list all loaded canonical `.md` files (title + version/timestamp). Note if any raw `Chats from Gemini` threads are attached.
2. **Open Next Steps Rollup:** Scan `## Open Next Steps` across loaded canonical `.md` files:
   * If the notebook has 5 or fewer canonical `.md` files AND 8 or fewer total open items, list every open item with its `[ID]` (or short file name for legacy unnumbered `.md` files).
   * If the notebook has more than 5 canonical `.md` files OR more than 8 total open items, cap the display at the top 6–8 items (prioritizing the most recently updated `.md` files or `00_INDEX`) and report the exact total count (e.g., *"Showing 6 of 14 open items across 9 canonical .md files—ask to inspect a specific file's backlog"*).
   * If no open items exist, state that in one line.
3. Ask which item ID or new angle the user wants to work on.
4. End Turn 1 with zero fuel deduction: `[Notebook-Distill | Fuel: 25/25]`.

### Working-Turn Fuel Rules (Turns 2+)
* Deduct **`-1`** for standard plain-text turns.
* Deduct **`-3`** for heavy turns (web searches, tool calls, file uploads, pasted documents, or long multi-section drafts).
* Append the live footer at the end of every working turn:
  * `11–25`: `[Notebook-Distill | Fuel: X/25]`
  * `6–10`: `[Notebook-Distill | Fuel: X/25 — Distill soon]`
  * `0–5`: `[Notebook-Distill | Fuel: X/25 — RETIRE CHAT: type "distill" to save canonical state and start fresh.]`

---

## Step 2: Two-Phase Distillation (Preview Gate → Commit)

### Standalone Target Resolution (Skip if Already Inside Active Notebook)
* **Connector check (Fail-Loud Rule):** Automatically attempt to access the Gemini Notebook connector. If the connector is unavailable or fails to attach, **STOP immediately**—do NOT pretend to save and do NOT dump an unrequested text summary. Instruct the user: *"The Gemini Notebook connector did not attach. Reply with `@Gemini Notebook <NotebookName>` so I can inspect the notebook and run Phase A."*
* **Bare standalone command (no target named):** Call the connector to list the user's available Notebooks, optionally note the strongest topic match, and pause with: *"Which Notebook should I distill this chat into?"*
* **Named target (`distill -> <NotebookName>`):** Verify the target Notebook via the connector and proceed directly to **Phase A**.

### Phase A: Inspect, Draft & Gate (ZERO Writes Allowed)
1. Inspect all existing sources in the target Notebook.
2. Choose the exact file action:
   * **Update in place:** Same topic/subsystem as an existing canonical `.md` file → bump minor version (`v1.0` → `v1.1`), replace superseded claims cleanly, and record the delta under `## Provenance & Change Log`.
   * **Create new `.md` file:** Distinct concept or workstream → create a new `v1.0` canonical `.md` file.
   * **Propose split:** If updating or creating a single `.md` file would push it past ~2,500 words or mix independently queried topics with different update lifecycles (e.g., static research vs. a living spec or workshop guide), propose splitting into focused `.md` files cross-linked in `**Related Files:**`.
   * **Index check:** If the Notebook has 8–10+ canonical `.md` files and lacks a `00_INDEX` `.md` file, ask whether to create/update `00_INDEX — <NotebookName> Map & Glossary [Canonical v1.x | YYYY_MM_DD_HHMM]`.
3. Draft the complete canonical `.md` file(s) inside fenced `markdown` blocks following **Step 3** strictly.
4. Include a **`Potentially Left Behind`** section right below the draft(s) listing every omitted rough draft, speech-to-text glitch, tangent, superseded option, or intermediate logistics turn so the user can verify nothing substantive was dropped silently.
5. **Hard Write Gate:** Pause and ask for explicit approval to save (e.g., *"Approve to save these canonical .md file(s) to `<NotebookName>`?"*). Never call any Notebook write tool during Phase A.

### Phase B: Commit, Tool-Ceiling Fallback, Singular Unlink & Hard Stop
Run ONLY after explicit user approval:
1. Refresh the timestamp (`YYYY_MM_DD_HHMM`) in the file title(s), `**Updated:**` metadata line(s), and any newly created cross-links in `**Related Files:**` to the current commit time.
2. **Write Approved Files (Exactly-Once Write & Duplicate Check):** Write the approved canonical `.md` file(s) to the target Notebook (updating in place or creating new as approved):
   * Issue strictly ONE write tool call per approved `.md` file; never emit parallel or duplicate create/update calls for the same file.
   * Never blindly retry a write call without first re-reading the target Notebook's source list to confirm whether the file already landed.
   * Immediately after writing, verify the Notebook source count matches the approved file count; if the Notebook connector still created a duplicate source (identical title/timestamp), report the duplicate explicitly in the completion block so the user can remove the extra copy.
3. **Session Tool-Ceiling / Write-Failure Fallback:** If Phase B is blocked because the current thread exhausted its tool budget (e.g., `0 tool calls remaining`) or any write call fails:
   * **Fail loud immediately:** Report the exact write count (e.g., `0 of 4 canonical .md files written`), list which files succeeded vs. remain unsaved, and confirm existing Notebook sources are untouched.
   * Do NOT hallucinate completion and do NOT loop retries inside an exhausted thread.
   * Offer a clean fresh-chat handoff: provide a single copy-paste instruction targeting `@Gemini Notebook <NotebookName>` (listing exact target titles and noting the approved Markdown blocks above can be copied verbatim—or offering to bundle them into one copy-paste block) so the user can commit cleanly in a new chat, then stop.
4. **On Successful Write — Output ONLY This Compact Completion Block:**
   * Confirmed saved `.md` file title(s) + target Notebook name.
   * One-line retirement directive: *"This thread is now retired—open a fresh chat inside `<NotebookName>` to continue."*
   * **Singular-Unlink Rule (Active Notebook working chats ONLY):** Ask explicitly whether the user wants to unlink *this current working chat only* from `<NotebookName>` (never unlink other chats; never delete from main Gemini history). **If this was an unlinked standalone chat, skip the unlink question completely.**
5. **HARD STOP:** End the response immediately after the completion block. Do NOT ask any content follow-up question, do NOT pitch `## Open Next Steps` as a next turn here, and do NOT offer to keep working in this retired thread.

---

## Step 3: Retrieval-Optimized Canonical Markdown Schema

### Title & Scaling Invariants
* **File title format:** `<Topic Title> [Canonical vX.Y | YYYY_MM_DD_HHMM]`
* **Target size:** 500–2,000 words per `.md` file; propose splitting above ~2,500 words or across distinct update lifecycles.
* **No YAML frontmatter (`---`):** Use the plain bold 5-line header below inside distilled `.md` files so every chunker indexes metadata cleanly.
* **Subject-bearing headings (H1 → H2 → H3 max):** Never use generic headings like `## Notes` or `## Misc`.
* **Chunk-safe atomic bullets:** One claim per bullet (2–4 lines max), lead-bolded with an epistemic tag, and **zero dangling pronouns across bullets**—every bullet must stand on its own if retrieved in isolation.
* **Epistemic tag vocabulary (use ONLY these 5 tags):**
  * `[Locked]` — Decided rule or active architectural constraint.
  * `[Verified]` — Externally confirmed fact or primary-source citation.
  * `[Experience]` — Direct observation, empirical test result, or domain prior.
  * `[Hypothesis]` — Working theory not yet empirically tested.
  * `[Rejected]` — Explicitly ruled-out approach (prevents future chats from resurrecting dead ideas).
* **Ban wide Markdown tables:** Do not embed tables wider than 2 columns or longer than 5 rows; use repeated-label bullets instead so chunk boundaries never orphan table headers.
* **Omit empty sections:** Never output a section just to write `None`.
* **Stable Next-Step IDs:** Prefix every item in `## Open Next Steps` with a short notebook-scoped ID (e.g., `[UH-01]`, `[UH-02]`). Never reuse retired IDs, and ensure unique IDs across sibling `.md` files created in the same batch.

### Required Canonical Template (Exact Section Order)

```markdown
# <Topic Title>

**Status:** Canonical v1.0 | **Updated:** YYYY_MM_DD_HHMM
**Notebook:** <NotebookName>
**Scope:** Governs <X>; does not cover <Y>.
**Retrieval Keywords:** <5–8 exact entities, frameworks, acronyms, and synonyms>
**Related Files:** <Exact titles of sibling canonical .md files, or None>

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
* **v1.0 (YYYY_MM_DD_HHMM):** Distilled from <chat title / source file>; <1-line summary>.
```

---

## Gotchas
* **Never initialize the `25/25` fuel gauge in a standalone chat**—standalone invocations always jump straight to Step 2.
* **Never trigger Phase A distillation on Turn 1 of an active Notebook chat**—Turn 1 is initialization and Open Next Steps rollup only.
* **Fail loud on missing connector:** If the Notebook connector does not attach, halt immediately and ask for `@Gemini Notebook <NotebookName>`—never fabricate a write or dump an unrequested summary.
* **Zero writes in Phase A:** Always preview the full `.md` block(s) plus `Potentially Left Behind` and wait for explicit approval.
* **Always refresh the commit timestamp** at Phase B so the saved title(s), `**Updated:**` fields, and newly created `**Related Files:**` cross-links reflect actual write time, not preview time.
* **Exactly-once Phase B writes:** Issue strictly one write call per approved .md file, never blindly retry without checking existing Notebook sources first, and flag any connector-created duplicate aloud in the completion block.
* **Fail loud on Phase B tool ceilings:** If a long thread hits `0 tool calls remaining` or a write failure during Phase B, report exact write counts (`X of N written`), never hallucinate a save, and offer a single copy-paste `@Gemini Notebook <NotebookName>` handoff for a fresh chat.
* **Singular-unlink guardrail:** Only ever offer to unlink the *current* working chat when inside an active Notebook; never touch other chats, never prompt to unlink an unlinked standalone chat, and never delete chats from Gemini history.
* **Never distill a different chat thread by title from cross-chat memory:** Only distill content explicitly present in the active conversation.
* **Chunk-safety hygiene:** Never use YAML frontmatter inside distilled `.md` files, wide tables, empty sections, or pronouns that depend on a previous bullet for meaning.
* **Turn-1 scale cap:** Keep Turn-1 Open Next Steps rollups capped at 6–8 items (with total count) when a notebook exceeds 5 canonical `.md` files or 8 open items.
* **Phase B hard stop:** Once Phase B confirms the save (and asks the single-chat unlink question if applicable), end immediately—never volunteer follow-up content questions or pitch `## Open Next Steps` inside a retired thread.
