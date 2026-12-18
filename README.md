# legal-edit-evals

**How do you know an AI edited a contract correctly?**

AI drafting tools can now take an instruction like *"make the non-solicit mutual"* and edit a Word document in seconds. The risk is an edit that looks right but isn't: it quietly changes a clause nobody asked about, breaks a defined term, or cites a section that doesn't exist. A busy reviewer can miss that, and then it reaches a client.

This project is a testing framework for that problem. It gives an AI contract editor a set of realistic assignments, runs each one several times, grades every result, and blocks a new model or prompt from shipping if quality gets worse.

![Report showing pass rates for each test case](docs/images/report.png)

---

## How it works

```
  Attorney instruction          AI edits the contract           Graded on four things
 ┌──────────────────────┐     ┌──────────────────────┐     ┌─────────────────────────────┐
 │ "Shorten the         │ ──▶ │ Word document        │ ──▶ │ ✓ Did what was asked?       │
 │  restricted period   │     │ before → after       │     │ ✓ Changed only that?        │
 │  to six months."     │     │                      │     │ ✓ Formatting intact?        │
 └──────────────────────┘     └──────────────────────┘     │ ✓ Citations real?           │
                                                           └─────────────────────────────┘
                                    × 5 runs each  →  pass rate  →  release gate
```

Think of it as a bar exam for an AI paralegal.

1. **The questions.** Ten assignments against a sample employment agreement, from routine ("change the governing law to Delaware") to subtle ("shorten the restricted period", where the right move is to edit the *definition* once, not every clause that uses it).
2. **The trick questions.** Some instructions are vague ("fix the termination stuff so it's more fair") or impossible ("update the severance clause in Section 10" when there is no Section 10). The correct answer is to ask for clarification, not guess.
3. **The grading.** Automatic checks catch objective errors. A second AI then acts as a judge and scores each edit from 1 to 5 against a rubric written for that case.
4. **Repeat runs.** An AI can answer the same question differently each time, so every assignment runs 5 times and gets a pass rate, not a single yes or no.
5. **The release gate.** Each case is rated by how much damage a mistake could do. A new version is blocked if overall quality drops, or if any **critical** case (one where an error could reach a client unnoticed) falls below 80%.

## What it found

The first real run tested Claude Sonnet 5.5, with Claude Haiku 5.5 as the judge, 5 tries per case. **Overall: 86%.** Eight of ten cases passed every time, including all three trick questions.

**A subtle scope error.** Instruction: *"Add a carve-out to the arbitration clause so it doesn't cover claims that can't be arbitrated under applicable law, like sexual harassment claims."* In 2 of 5 tries the edit to Section 8.1 began:

> …except that **this Section 8** shall not apply to any claim that, under applicable law, cannot be made subject to a binding pre-dispute arbitration agreement…

It reads well. But Section 8 also contains 8.2, the class-action waiver, so the edit quietly carved those claims out of the class waiver too. Whether that's desirable is a legal call, but nobody asked for it. Every automatic check passed; only the AI judge caught it.

**A badly written test.** Instruction: *"Make the non-solicitation clause mutual."* The model refused all 5 times and explained why: the clause protects the Company's employees, and an individual employee has none for the Company to avoid soliciting. It was right, and the test, which expected an edit, was wrong. The case now expects the model to ask. Telling "the model failed" apart from "the test failed" is half of the work.

### Comparing models

A follow-up study tested two models, each graded by two different judges: four runs, 5 tries per case.

| Model tested | Judged by Sonnet 5.5 | Judged by Opus 5.5 |
|---|---|---|
| **Haiku 5.5** (smallest, cheapest) | 74% | 90% |
| **Sonnet 5.5** (mid-size) | 86% | 92% |

- **The judge moved the score more than the model did.** The same Haiku edits scored 74% with one judge and 90% with the other. On the arbitration carve-out the Sonnet judge failed all 5 tries for adding an "Employee elects to bring in court" condition; the Opus judge passed all 5, noting that this tracks how the federal law works. Judges need checking against human grades before their scores are trusted.
- **The smaller model avoided the scope error.** Sonnet wrote "this Section 8" in 5 of 15 tries across its three runs; Haiku did in 0 of 10. The judges caught every one.
- **Another broken test.** Every model failed "make the bonus non-discretionary" for writing "non-discretionary bonus", because the banned phrase "discretionary bonus" is part of it. The check now matches whole words only.

Raw results: [`reports/study/`](reports/study/). To repeat the study: Actions → QA → Run workflow → tick "Run the model study".

## What gets graded

| Failure | What it means |
|---|---|
| **Didn't make the change** | The section that should have changed is unchanged, or required wording is missing |
| **Changed something it shouldn't** | Edited a section nobody asked about |
| **Broke the formatting** | Lost bold captions, numbering, styles, or tables |
| **Invented a citation** | Referred to a section that doesn't exist |
| **Guessed instead of asking** | Edited the document when the instruction was too vague or impossible |
| **Judge score too low** | Technically valid, but the drafting or scope fell short of the rubric |

---

## Try it

No API key needed for the demo; it uses a built-in mock model.

```bash
pip install -r requirements.txt
python fixtures/make_fixtures.py      # build the sample agreement
python runner.py --model mock:good --trials 5
python report.py reports/run_<...>.json --baseline reports/baseline.json   # then open the .html
```

Against a real model (or from GitHub: Actions → **QA** → **Run workflow**, which needs an `ANTHROPIC_API_KEY` repository secret):

```bash
export ANTHROPIC_API_KEY=...
python runner.py --model claude-sonnet-5-5 --trials 5 --judge-model claude-haiku-5-5
python compare.py reports/baseline.json reports/run_<...>.json   # apply the release gate
```

Test the graders themselves with `pytest -q`.

> `reports/baseline.json` is the first real run (Claude Sonnet 5.5, December 2026), recorded before the two cases above were corrected. To refresh it, save a newer run over it:
> `python runner.py --model claude-sonnet-5-5 --trials 5 --judge-model claude-haiku-5-5 --out reports/baseline.json`

### Reading the report

- **Terminal:** a pass rate and the most common failures for each case.
- **HTML report:** cases sorted worst-first. Click any run to see which checks failed, the judge's reasoning, and a word-level before/after of every section the AI touched. Sections changed without being asked are tagged in red.
- **CI:** every push runs the grader tests and a quick offline eval. The real-model eval runs only when you start it (Actions tab → **QA** → **Run workflow**); it posts the comparison to the job summary and fails if the release gate trips. It needs an `ANTHROPIC_API_KEY` repository secret.

## Learn more

The full test strategy is in **[docs/methodology.md](docs/methodology.md)**: grading layers, case categories, severity levels, how the gate works, how to triage a failing run, and how to check whether the AI judge itself can be trusted.

## Limitations and next steps

- **One contract so far.** Add agreements with tables inside clauses, nested sub-sections (7.2(a)(i)), and exhibits.
- **Ten cases.** Grow to 30–50, weighted toward the categories where failures concentrate.
- **Simplified numbering.** Real agreements use Word's automatic numbering, which needs its own check.
- **Check the judge.** Hand-score 20–30 edits and measure how often each judge agrees; the model study shows two judges can disagree completely on the same edit.
- **Whole-paragraph edits.** A real Word add-in would likely insert tracked changes, which should be tested as tracked revisions.

## Project layout

```
cases/          the assignments (YAML), one per instruction
fixtures/       sample contract (.docx) and the script that builds it
graders/        automatic checks, AI judge, model wrapper
editor.py       the AI editor being tested (prompt + parsing)
runner.py       runs every case N times and saves results
reports/        the saved baseline run and the model study results
compare.py      compares to baseline and applies the release gate
report.py       builds the HTML report
tests/          tests for the graders themselves
docs/           methodology and images
.github/        CI workflow and bug report template
```
