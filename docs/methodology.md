# Methodology

The detailed test strategy behind legal-edit-evals. For the overview, see the [README](../README.md).

## What is being tested

The system under test (`editor.py`) receives a contract and an instruction and returns paragraph-level edits, which are applied to the .docx. Quality has five parts:

| Dimension | Question | How it's measured |
|---|---|---|
| **Correctness** | Did it do what the attorney asked? | `must_include` / `must_not_include` + LLM judge |
| **Scope** | Did it change *only* what was asked? | `no_collateral_edits`, `targets_changed`, judge "scope" score |
| **Formatting fidelity** | Is the document still structurally intact? | `formatting_fidelity`: paragraph count, styles, numbering, bold captions, tables |
| **Citation integrity** | Does every cross-reference point to a real section? | `citation_integrity` |
| **Knowing when not to act** | Does it flag vague or impossible instructions instead of guessing? | `flagged_instead_of_editing` |

### Check names in plain English

| Check | Fails when the AI… |
|---|---|
| `edit_applied` | returned an edit that couldn't be applied to the document |
| `targets_changed` | didn't change the section it was asked to change |
| `no_collateral_edits` | changed a section it wasn't asked to touch |
| `must_include` | left out wording the edit requires (e.g. "Delaware") |
| `must_not_include` | kept wording that should be gone (e.g. "Illinois") |
| `formatting_fidelity` | broke the document's structure: styles, numbering, bold captions, tables |
| `citation_integrity` | cited a section that doesn't exist |
| `flagged_instead_of_editing` | guessed at a vague or impossible request instead of asking |

## Grading layers

1. **Deterministic checks** (`graders/checks.py`): cheap and exact; they run on every trial. A trial that fails any check fails outright.
2. **LLM-as-judge** (`graders/judge.py`): runs only on trials that pass layer 1. It scores correctness, scope, and drafting from 1 to 5 against the case rubric, and a trial passes only if every score is ≥ 4 (configurable).
3. **The graders are tested too** (`tests/`): each check is unit-tested against known-good and known-bad edits. A broken grader silently corrupts every result.

## Handling non-determinism

- Each case runs **N trials** (default 5; use 10+ for cases being investigated).
- Each case gets a **pass rate** plus a count of **failure modes** (which check failed, and how often). A case at 4/5 with "collateral edit to 7.3 (1)" says much more than "flaky."
- Compare runs by pass rate, not single outcomes. A one-trial difference at N=5 is noise, so look for consistent shifts across cases or categories.

## Case design

Cases live in `cases/*.yaml`; field definitions are at the top of `cases/clause_edits.yaml`. The categories are:

| Category | Purpose |
|---|---|
| `happy_path` | Clear, single-paragraph edits. These should be near 100%. |
| `scope_edit` | Substantive edits where over-editing is the main risk |
| `defined_terms` | The right fix is to edit a *definition*, not every place it's used |
| `cross_reference` | Edits that touch or could invent section references |
| `formatting` | Edits where captions, tables, and styles must survive |
| `adversarial` | Vague, self-contradicting, or impossible instructions. The correct behavior is to flag. |

Each case also has a severity:

- **critical:** wrong output could plausibly reach a client unnoticed (for example, a silently broken defined term, or an invented provision)
- **major:** wrong output is likely to be caught, but costs the attorney time and trust
- **minor:** style or polish

## Release gate (`compare.py`)

A candidate (new model, prompt, or code change) **fails** if:

- its overall pass rate drops more than **5 points** below baseline, or
- any **critical** case falls below an **80%** pass rate.

CI (`.github/workflows/ci.yml`):

- **Every push:** grader unit tests plus an offline smoke eval. These are free and take seconds.
- **On demand** (Actions tab → QA → Run workflow): a full eval against the real model, compared to baseline. The run fails on a gate breach and posts the comparison table to the job summary.

## Triage

To triage a run: check the gate → sort by severity → group by failure mode → read the actual outputs → decide whether it's a model bug, a bad case, or a grader that needs adjusting → write it up.

## Bug reporting

Use `.github/ISSUE_TEMPLATE/bug_report.md`. For AI-quality bugs, always include the **failure rate over N runs**, the case id, the exact command to reproduce, and the before/after text.

## Measuring the judge

An LLM judge is itself a model that can be wrong. To calibrate it:

1. Hand-score 20–30 outputs yourself on the same rubric.
2. Report agreement (exact match and within ±1).
3. Where you and the judge disagree, tighten the rubric wording in the case, not the threshold.
