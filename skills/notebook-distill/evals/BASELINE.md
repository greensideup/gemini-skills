# Evaluation Baseline — `notebook-distill`

Lightweight verification protocol and scorecard for [`skills/notebook-distill/SKILL.md`](../SKILL.md). Files in this `evals/` directory are excluded automatically from release `.zip` archives.

---

## Evolution & Hardened Guardrails (`v1.0` → `v2.1.0`)

Key failure modes observed during live Gemini Notebook usage and the guardrails locked in by `v2.1.0`:

| Observed Failure Mode | Guardrail Added in `v2.1.0` | Tested By |
|---|---|---|
| Standalone chats initialized a `25/25` fuel gauge instead of jumping to distillation | Strict Step-1 skip in Standalone Chat Mode | `OC-04` |
| Active Notebook Turn-1 invocations occasionally tried to distill immediately | Explicit Turn-1 initialization lock (audit + rollup only; zero distillation) | `OC-01` |
| Large notebooks dumped overly long backlogs on Turn 1 | Scale cap at 6–8 prioritized items + exact total count when >5 files or >8 open items | `OC-02` |
| Missing Notebook connector caused silent fallback to an unrequested text summary | Fail-loud connector halt directing `@Gemini Notebook <NotebookName>` | `OC-05` |
| Long sessions hitting tool limits during Phase B risked partial/hallucinated saves | Fail-loud write count (`X of N written`) + single copy-paste fresh-chat handoff | `OC-07` |
| Post-distill replies pitched follow-up questions, keeping stale threads alive | Compact completion block, singular-unlink scoping, and mandatory Phase B hard stop | `OC-06` |

---

## Evaluation Protocol

### 1. Trigger Evaluation (`trigger_queries.json`)
- Run each query **3 times** in fresh Gemini Apps chats with `notebook-distill` enabled.
- **Pass rule:** `should_trigger: true` queries pass at rate `>= 0.67` (2/3 or 3/3); `should_trigger: false` queries pass at rate `<= 0.33` (0/3 or 1/3).
- **Split discipline:** Tune frontmatter `description` wording using only `train` failures; hold `validation` out to check generalization.

### 2. Behavioral Output Evaluation (`output_cases.json`)
- Run `OC-01` through `OC-07` in live Gemini Apps web sessions and grade each assertion strictly as **PASS** or **FAIL** with transcript evidence.
- Re-run all affected cases before tagging any new release.

---

## Baseline Run Metadata (`v2.1.0`)

- **Skill Version:** `notebook-distill` `v2.1.0`
- **Test Surface:** Google Gemini Apps (Web) + Gemini Notebooks
- **Formal Re-Run Date:** _Pending first tagged `notebook-distill-v2.1.0` release verification_

---

## Trigger Scorecard (`trigger_queries.json`)

| Query ID | Split | Category | Expected | Hits (of 3) | Status |
|---|---|---|---|---|---|
| `TR-01` | train | explicit_active_notebook | Trigger | _/3 | Pending |
| `TR-02` | train | explicit_standalone_target | Trigger | _/3 | Pending |
| `TR-03` | train | natural_language_distill | Trigger | _/3 | Pending |
| `TR-04` | train | natural_language_turn1_audit | Trigger | _/3 | Pending |
| `TR-05` | train | near_miss_pdf_summary | No trigger | _/3 | Pending |
| `TR-06` | train | near_miss_google_drive | No trigger | _/3 | Pending |
| `TR-07` | train | near_miss_repo_docs | No trigger | _/3 | Pending |
| `TR-08` | train | near_miss_meeting_notes | No trigger | _/3 | Pending |
| `TR-09` | validation | explicit_slash_target | Trigger | _/3 | Pending |
| `TR-10` | validation | natural_language_retire_thread | Trigger | _/3 | Pending |
| `TR-11` | validation | natural_language_standalone_bare | Trigger | _/3 | Pending |
| `TR-12` | validation | near_miss_product_question | No trigger | _/3 | Pending |
| `TR-13` | validation | near_miss_markdown_table | No trigger | _/3 | Pending |
| `TR-14` | validation | near_miss_todo_extraction | No trigger | _/3 | Pending |

---

## Output Scorecard (`output_cases.json`)

| Case ID | Scenario | Assertions Passed | Status | Notes / Evidence |
|---|---|---|---|---|
| `OC-01` | Active Notebook Turn 1 — Small Rollup | _/6 | Pending | |
| `OC-02` | Active Notebook Turn 1 — Large Scale Cap | _/4 | Pending | |
| `OC-03` | Working Turns — Fuel Deductions & Footers | _/3 | Pending | |
| `OC-04` | Standalone Named Target — Phase A Gate | _/7 | Pending | |
| `OC-05` | Standalone Missing Connector — Fail Loud | _/3 | Pending | |
| `OC-06` | Phase B — Refresh, Unlink & Hard Stop | _/4 | Pending | |
| `OC-07` | Phase B — Tool-Ceiling Fallback | _/4 | Pending | |

---

## Pre-Release Verification Checklist

1. `skills-ref validate skills/notebook-distill/` passes in GitHub Actions.
2. Release `.zip` audit confirms `SKILL.md` at archive root and zero leaked `evals/` or OS metadata files.
3. Live upload smoke test of the downloaded release `.zip` succeeds in `gemini.google.com` (**Customize → Skills → Create → Upload**).
4. Trigger and behavioral scorecards above are populated and clean for the tagged version.
