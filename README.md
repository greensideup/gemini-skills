# Gemini Skills

Verified, drop-in custom skills for **Google Gemini Apps**, structured under the open [Agent Skills Specification](https://agentskills.io/specification) (`skills/<skill-name>/SKILL.md`).

> **Compatibility:** Skills in this repository are built and tested for **Google Gemini Apps (web)** unless marked otherwise in the table below. Each skill declares its exact runtime prerequisites in its `SKILL.md` `compatibility` frontmatter field.

> **Plain-Markdown Trust Guarantee:** Every skill here is **plain Markdown only (`SKILL.md`)—no executable scripts, binaries, or hidden network calls**. Read `SKILL.md` directly on GitHub before uploading it to your account.

---

## Available Skills

| Skill | Version | Target Runtime | Purpose |
|---|---|---|---|
| [`chat-to-notebook`](./skills/chat-to-notebook/SKILL.md) | `v2.2.1` | Gemini Apps (Web) + Gemini Notebooks | Manages active Gemini Notebook sessions (strictly read-only Turn-1 source/chat audit with Turn-2 Shrink-Guarded Auto-Sweep, intent-aware Open Next Steps, focus tracking, and a 25-point context fuel gauge) and distills or consolidates chats into retrieval-optimized, versioned canonical `.md` files. |

---

## Install Into Gemini Apps

Gemini Apps accepts a single `SKILL.md` file, an unzipped skill folder, or a `.zip` archive with `SKILL.md` at the archive root (allowed internal file types: `PDF`, `CSV`, `PY`, `TXT`, `MD`; up to 100 files / 100 MB).

### Option A: Single-file upload (fastest for `chat-to-notebook`)
1. Open the skill's `SKILL.md` file on GitHub (e.g., [`skills/chat-to-notebook/SKILL.md`](./skills/chat-to-notebook/SKILL.md)) and click **Download raw file**.
2. In Gemini Apps, open **Customize → Skills → Create → Upload**.
3. Drag or select the downloaded `SKILL.md` file, click **Continue**, and save.
4. Confirm the skill's toggle is turned on.

### Option B: Pre-packaged Release `.zip` (1-download, 1-upload)
1. Go to [**Releases**](https://github.com/greensideup/gemini-skills/releases) and download `<skill-name>-vX.Y.Z.zip` (built automatically with `SKILL.md` at the archive root and `evals/` excluded).
2. In Gemini Apps, open **Customize → Skills → Create → Upload**.
3. Upload the `.zip` archive directly, click **Continue**, and save.

> **macOS Safari Note:** Safari's *"Open 'safe' files after downloading"* setting automatically unzips `.zip` downloads into a folder. If Safari unzips your download, either upload the unzipped folder directly (verify `SKILL.md` sits directly inside it) or right-click the folder → **Compress** before uploading.

### Option C: Unzipped folder upload (from full repository download)
1. Click **Code → Download ZIP** on this repository and **unzip** it locally. *(Do not upload GitHub's repo-wide ZIP directly—it nests files under an outer `gemini-skills-main/` folder.)*
2. In Gemini Apps, open **Customize → Skills → Create → Upload**.
3. Select the specific inner skill subfolder (e.g., `gemini-skills-main/skills/chat-to-notebook/`, with `SKILL.md` at its root), click **Continue**, and save.

### Updating an Existing Skill
1. Download the latest `SKILL.md` or release `.zip` from [**Releases**](https://github.com/greensideup/gemini-skills/releases).
2. In Gemini Apps, open **Customize → Skills** and select the installed skill.
3. Click **More → Replace skill**, upload the new file or `.zip`, review the changes, save, and verify the skill's toggle stays enabled.

### How to Invoke (`@`)
Gemini Apps supports automatic intent matching when a skill is enabled, as well as explicit invocation using **`@`** followed by the skill name (for example, `@chat-to-notebook`).

### CLI Discovery Note
Because skills follow the standard `skills/<skill-name>/SKILL.md` layout, CLI installers (`gemini skills install https://github.com/greensideup/gemini-skills.git --path skills/<skill-name>` and `npx skills add greensideup/gemini-skills`) can discover them automatically—check each skill's **Target Runtime** column before installing into a coding CLI.

---

## Using `chat-to-notebook`

Copy-paste prompts covering all operating modes:

### 1. Active Notebook Session — Turn 1 (Audit & Initialize)
Open a fresh chat **inside an active Gemini Notebook** and send:

```text
@chat-to-notebook
```

Gemini stays strictly read-only on Turn 1 (preserving clean chat auto-titling), prints an exception-only status line for loaded canonical `[C]` files and prior chats, applies a `>10%` Shrink Guard before queuing superseded versions and prior chats for Turn-2 Auto-Sweep, surfaces intent-aware `## Open Next Steps` (up to 5–6 top items on a bare start, or skips backlog scanning when you include a topic or `[ID]`), and starts fuel tracking at `25/25` without running distillation early.

### 2. Active Notebook Session — Working Turns (Turns 2+)
Work normally in the thread (for example, `"Let's work through [NB-02] and compare caching strategies."`). On Turn 2 (once the chat title is locked), any queued superseded `[vX.Y-1]` files and prior chats fire in a single Shrink-Guarded Auto-Sweep prompt (confirming cleans up in one click; canceling falls back to Exceptions). The skill deducts `-1` for standard plain-text turns and `-3` for heavy turns (web searches, tool calls, file uploads, pasted documents, or long multi-section drafts), appending a live footer to every response:

```text
[chat-to-notebook | Focus: Session Init | Fuel: 25/25]
[chat-to-notebook | Focus: NB-02 | Fuel: 22/25]
[chat-to-notebook | Focus: NB-02 | Fuel: 8/25 - Distill soon]
[chat-to-notebook | Focus: NB-02 | Fuel: 4/25 - RETIRE CHAT: type "distill" to save canonical state and start fresh.]
```

### 3. Active Notebook Session — Retire & Distill
When fuel is low or a workstream is complete, send:

```text
distill
```

* **Phase A (Zero Writes):** Runs a fresh `list_sources` and mandatory single-file scoped `retrieve_relevant_chunks` read on any file being updated, presents a triage preview (`Delta Check` + `Potentially Left Behind`) without pre-dumping full Markdown, and waits for your explicit approval.
* **Phase B (After You Approve):** Drafts full chunk-safe canonical `.md` block(s) with epistemic tags (`[Locked]`, `[Verified]`, `[Experience]`, `[Hypothesis]`, `[Rejected]`), refreshes commit timestamps, creates the approved `[C] <Topic Title> [vX.Y]` file(s) without deleting in Phase B (deferring superseded `[vX.Y-1]` cleanup to Turn 2 of the next fresh chat), sanitizes any blocked URL(s) to plain text for one automatic retry if `batch_create_sources` returns `PERMISSION_DENIED` (otherwise failing loud with exact counts and a fresh-chat handoff), prints a compact completion block with a next-chat starter, and stops immediately.

### 4. Standalone Chat — Distill to a Named Notebook
Inside any regular (non-Notebook) Gemini chat, send:

```text
@chat-to-notebook distill -> ProjectAtlas
```

The skill skips Step 1 completely (no `25/25` fuel gauge), verifies `ProjectAtlas` via the Gemini Notebook connector, and jumps straight to the Phase A preview gate. On commit, it omits the active-chat unlinking guidance since the standalone chat was never linked.

### 5. Standalone Chat — Bare Invocation (Pick Target Interactively)
Inside any regular Gemini chat without naming a target, send:

```text
@chat-to-notebook
```

The skill skips Step 1, lists your available Gemini Notebooks via the connector, and asks *"Which Notebook should I distill this chat into?"* before running Phase A.

---

## Repository Structure

```text
greensideup/gemini-skills/
├── .github/workflows/release-zips.yml   # skills-ref validation + Gemini-clean release ZIPs
├── skills/
│   └── chat-to-notebook/
│       ├── SKILL.md                     # v2.2.1 skill (plain Markdown)
│       └── evals/                       # Excluded from release ZIPs
│           ├── BASELINE.md              # Evaluation protocol & baseline scorecard
│           ├── output_cases.json        # Behavioral regression assertions
│           └── trigger_queries.json     # Train/validation trigger & near-miss prompts
├── templates/
│   └── live-smoke-test-runbook.html     # Offline, config-driven Live Smoke Test Runbook (STR) template
├── CHANGELOG.md                         # SemVer release history
├── LICENSE                              # MIT License
└── README.md                            # Install & adoption guide
```

---

## Versioning, Validation & Design Rules

* Every skill here is empirically verified end-to-end before tagging a release—see [`skills/chat-to-notebook/evals/BASELINE.md`](./skills/chat-to-notebook/evals/BASELINE.md) for the trigger and behavioral evaluation suite.
* Release history and breaking changes are tracked under SemVer in [`CHANGELOG.md`](./CHANGELOG.md).
* Skills enforce fail-loud tool handling, strict write gates, and zero hidden assumptions—no personal formatting wrappers or private workflow rules are bundled.

## License

Released under the [MIT License](./LICENSE).
