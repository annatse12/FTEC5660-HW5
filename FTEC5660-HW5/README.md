# FTEC5660 Homework 5: A Self-Improving Analyst

An equity research desk answers questions about company annual reports in its
own **house style**. For example, it may always answer "the change in revenue"
as a percentage, or "growth over three years" as an average per year. The
house style is **not written down anywhere**. New analysts learn it by being
corrected.

In this homework your LLM analyst learns the house style the same way. You
build a **self-improving loop** (Pattern 16, Learning and Adaptation; Tutorial
11, Part 3):

```
   instructions ──► answer last quarter's questions ──► compare with the desk
        ▲                                                       │
        │ keep the new version only if it scores better         ▼
   new instructions ◄────────── an optimizer LLM reads the mistakes
```

**We grade your loop, not your instructions.** Task 1 runs your `improve()`
on a different desk (also a research desk, with the same kinds of questions)
whose house style is different. Rules you copy by hand from this desk's
answers will not help there: only a loop that really learns will.

## The data

`public_desk/` is the Harbour Equity Research desk:

| File | Questions | What it is for |
| --- | --- | --- |
| `learn.json` | 80 | last quarter's questions **with the desk's answers**: find the mistakes here |
| `check.json` | 100 | more answered questions: test a new version here before you keep it |
| `test.json` | 100 | new questions, used only at the end to print your score |

Each question is about a **real** table and its notes from a company's annual
report (from the TAT-QA dataset, see below). One item looks like this (shortened):

```json
{
  "id": "L000",
  "report": "TABLE\n | 2019 | 2018\nPackaging | 110 | 102\n...\n\nTEXT\n[1] ...",
  "question": "What was the average Packaging over 2018 and 2019?",
  "answer": 106.0
}
```

`answer` is always a number: an amount in the units of the table, or a
percentage written as a number (12.5 means 12.5%). An answer is **correct** if
it is within 0.5% of the desk's number (or within 0.01). So **do not round**:
3.0 for 3.0221 is wrong. Watch for optimizer rules like "round to one decimal".

## Setup

You need **Python 3.10 or newer** (on a Mac, the built-in `python3` may be 3.9:
install a newer Python, e.g. from python.org, and use `python3.12 -m venv .venv`).

```bash
git clone <your fork's url>
cd FTEC5660-HW5
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "DEEPSEEK_API_KEY=your_key_here" > .env
python3 hw5.py --desk public_desk
```

The starter runs as it is, without learning anything. It prints the score of
`INITIAL_INSTRUCTIONS` on `test.json` and writes:

- `best_instructions.txt`: the instructions your loop kept,
- `history.csv`: one row per round of your loop,
- `results.csv`: every test question with your answer and the desk's answer.

A full run with a working loop takes about 5-15 minutes and about US$0.30-0.50
of DeepSeek credit.

## What you write

In `hw5.py`:

| Part | Must you change it? | What it is |
| --- | --- | --- |
| `improve(llm, llm_creative, learn, check, max_rounds)` | **yes** (`### YOUR CODE HERE`) | your self-improving loop; returns `(best_instructions, history)` |
| `INITIAL_INSTRUCTIONS` | optional | where the loop starts (do **not** write this desk's house style here) |
| `answer(llm, instructions, item)` | optional | how the analyst answers one question; e.g. ask for a formula and compute it with `calc()` |

`llm` (temperature 0) answers the questions. `llm_creative` (temperature 0.8)
is for your optimizer, which writes new instructions. Useful helpers, all
provided:

| Helper | What it does |
| --- | --- |
| `score(llm, instructions, items)` | answers every item, returns `(accuracy %, rows)`; each row has `id`, `question`, `report`, `model_answer`, `correct_answer`, `correct` |
| `mistake_text(row)` | one wrong row as text, ready for your optimizer prompt |
| `ask(llm, system, user)` | one model call, returns the reply text |
| `parse_json(text)`, `to_float(x)` | read the model's JSON reply / a number |
| `calc(formula)` | a safe calculator: `calc("(169.8 - 157.5) / 157.5 * 100")` |

Limits (set in `hw5.py`, the same when we grade): at most **5 rounds** and
**1,500 model calls** in `improve()`. After 1,500 calls the model returns empty
replies, so stop before that. One `score()` on `check.json` is 100 calls.

## Data source

The tables and their notes come from TAT-QA (Zhu et al., "TAT-QA: A Question
Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance",
ACL 2021, <https://github.com/NExTplusplus/TAT-QA>), licence CC BY 4.0. The
questions and the desks' answers were written for this course.

## Homework 5 solution

### The loop

```mermaid
flowchart TD
    A[INITIAL_INSTRUCTIONS] --> B[score on check.json]
    B --> C[score on learn.json]
    C --> D{any wrong?}
    D -- no --> K[stop, return best]
    D -- yes --> E[pick_mistakes: up to 2 per kind, max 12]
    E --> F[llm_creative rewrites instructions]
    F --> G[score new on check.json]
    G --> H{new_check >= best_check + 1.5?}
    H -- yes --> I[keep new]
    H -- no --> J[discard]
    I --> C
    J --> C
```

`improve()` starts from plain `INITIAL_INSTRUCTIONS` and scores it on
`check.json`. Each round it scores the current best on `learn.json`, takes the
wrong answers, and picks at most 2 mistakes per question kind (change, growth,
share, by how much, average, ratio), capped at 12 total, so the optimizer sees
different kinds of errors rather than ten of the same kind. The optimizer
(`llm_creative`, temperature 0.8) is prompted to infer the house style from
**multiple** mistakes, write rules for **kinds** of questions (not one
company), state each formula explicitly, **not** add any rounding rule, and
keep still-correct parts of the old instructions. New instructions are scored
on `check.json` and kept only if they beat the current best by at least
**1.5 percentage points** (`KEEP_MARGIN`), which filters lucky one-question
improvements. The loop stops after 5 rounds or when `learn` is fully correct.
The analyst (`answer()`) uses the default one-call JSON reply; it does not use
PAL, because the default already scored 100/100 on the public desk's test set.

### Check score per round and test score

| Round | check_score | kept |
| --- | --- | --- |
| 0 | 56.0 | True (start) |
| 1 | 85.0 | True |
| 2 | 100.0 | True |
| 3 | — | stopped: `learn` fully correct |

```
Round 0:  56.0  ███████████░░░░░░░░░░
Round 1:  85.0  █████████████████░░░░
Round 2: 100.0  ████████████████████
Round 3:  —     (early stop: learn 80/80 correct)
```

**Test score on `test.json`: 100 / 100 (100.0%)**

### What the loop learned

`best_instructions.txt` (the round-2 version) contains six house-style rules
plus a general precision rule. The loop found that the Harbour desk uses:

1. **change** as a percentage: `(X_B - X_A) / X_A * 100`, not an amount;
2. **by how much** as an **absolute amount** `X_B - X_A` — and this rule
   explicitly **overrides** the percentage convention used for "change in X";
3. **growth** as compound annual growth rate:
   `((X_B / X_A) ^ (1/n) - 1) * 100`, where `n` is the number of years;
4. **share** as `X / Y * 100`, and "change in share" as the difference in
   percentage points: `((X_B/Y_B) - (X_A/Y_A)) * 100`;
5. **average** as the arithmetic mean over the reported periods, and "average
   per year" in a growth context as CAGR;
6. a general rule to use the exact line item and periods and preserve full
   precision.

**Is any rule slightly wrong?** Yes — in **round 1**, the optimizer wrote
"By how much follows the same rule as change: report the percentage change",
which is wrong for this desk. That single error cost 15 points (85.0 vs
100.0). In **round 2**, the optimizer saw the remaining `by how much`
mistakes, corrected the rule to "absolute amount difference in the reported
units", and added an explicit override sentence. The check score rose to
100.0. The final `best_instructions.txt` contains **no rounding rule** and
**no company-specific rule**.

### One mistake the analyst still makes

On the public desk's `test.json` the analyst made **no mistakes** (100/100).
The closest call was **T018**:

> How did Contingent rentals as a share of Total rent expense change from
> 2017 to 2018?

The model answered `-0.0939251046`; the desk's answer is `-0.0939`, a relative
difference of 0.027%. This is not an analytical error: the desk itself rounded
to four decimal places, while the model kept full precision, and the model's
value is well inside the 0.5% tolerance. The learned rule "keep full precision
throughout the calculation and in the final answer" is doing its job — if the
analyst had rounded to one decimal, `-0.1` would have been outside the 0.5%
tolerance and the item would have been wrong.

The remaining risk on a private desk is not arithmetic but **wording
ambiguity**: an item whose phrasing sits on the boundary between "change"
(percentage) and "by how much" (amount) is the kind that needed the explicit
override rule in round 2 of this run. A table with two similarly named line
items (e.g. "Total rent expense" vs "Rent expense, net") is the other shape
where the analyst could pick the wrong row and still produce a plausible
number.