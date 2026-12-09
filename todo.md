# TODOs — BudgetSorter

_Verdict: **RETIRE**. See `reference.md` for the reasoning._

This is a wind-down list, not a backlog. Nothing below improves the code — the point is to
take the two reusable artifacts out, write down the idea so it is not lost, and stop the
repo from consuming review runs.

**Why RETIRE now, when 2026-10-30 said PARK.** The park verdict was correct and the park
produced exactly what a park produces: nothing. Last human-authored commit is `4892a79`
(2026-05-30) — over six months. Every commit since is automation: the LaluPi sync bot, two
daily reviews, two doer runs. Both doer runs landed their unblocking task (the fixture CSV
on 2026-09-22, the README on 2026-10-30) and neither was followed by a human touching the
repo. `last_run.json` set `next_review` to 2026-11-09; the routine skipped it and nobody
noticed for a month.

The new fact that turns PARK into RETIRE is about the salvage, not the stall. The receipt
half was always "the only novel part" — but the ~150 lines that implement it
(`Recipt_Budget/OCR_Parsing.py:45-107`) are a regex ladder: price-must-be-decimal-at-
end-of-line, a hand-written `ignore_keywords` list, largest-number-near-the-word-"total"
wins. That is the part a vision model now does in one call from the photo, with no
`\r\n` splitting and no keyword list to maintain. So the code is not the asset and never
becomes the asset. What survives is one sentence of intent — and a sentence does not need
a repository.

Also worth saying plainly: `_INDEX.md:58` calls this the most developed repo in the tier
at 587 LOC. Of 593 lines across six files, `trial.py` (151) is a near-duplicate of
`OCR_Parsing.py`, `main.py` (54) has never produced output, `img_crp.py` (28) is unrelated,
and `Plot_csv.py` (83) overlaps `csv_statement_analysis.py`. A bit over half the line count
is duplicate, dead, or redundant. It is the biggest repo in the tier the way a stack of
photocopies is a long document.

The bug list from 2026-10-30 is deliberately **not** carried forward. The forecast really
does print −£735.33 and `Plot_csv.py` really does report £7129.69 against £370.31 of spend
(both re-verified today, see `reference.md`). Fixing them would be work spent making a
retired tool slightly less wrong. They stay recorded as evidence that the code was never
executed, which is itself the argument for retiring it.

---

### 1. `[QUICK WIN ~15min]` `[DOCS]` Flip the README from parked to retired

`README.md:16-17` reads **"Status: parked as of 2026-10-30."** Change it to retired as of
2026-12-09, and add one line of the reason: six months without a human commit, and the
receipt-parsing approach the repo exists to implement has been superseded by vision-model
extraction.

Do this one **first and on its own**. It is the only task whose result survives everything
else: once the folder moves and GitHub shows an archive banner, the README is the only place
a human (or the next automated reviewer, who will not read `last_run.json`) learns *why*
rather than just *that*. Doing it after the move means doing it in a repo nobody opens.

---

### 2. `[CHORE]` Take the three things worth keeping out before anything moves

Exactly three, and the first two are files you can copy in a minute:

- **`sample_statement.csv`** — 15 synthetic rows with the genuine Revolut export header
  (`Type,Product,Started Date,Completed Date,Description,Amount,Fee,Currency,State,Balance`),
  correct sign convention, mixed debits/credits, two friend-transfer rows. Any future repo
  that touches a bank CSV wants this fixture and will otherwise hand-write it again. Copy it
  somewhere findable, not into the archive.
- **`.gitignore:25-45`** — the personal-finance block: blanket `*.csv`, `*.jpeg`, `*.xlsx`,
  `*.db` with a single narrow negation for the one safe fixture (`:30`). That pattern is the
  reason this repo's history is clean (verified: the only data files ever committed are
  `sample_statement.csv` and an early `last_run.json` — no statements, no receipt images).
  Worth reusing verbatim.
- **The idea, in one line in `_agents/IDEAS.md`** — item-level spend tracking from receipt
  photos, because no bank export gives you line items. Add the finding that kills the old
  approach: do it as a single vision-model call on the image, not an OCR-then-regex pipeline.
  Note the dead end too — the statement-analysis half duplicates what the Revolut app already
  shows from the same export, so a revival should not rebuild it.

Everything else in the tree is a copy, dead, or wrong.

---

### 3. `[CHORE]` Archive on GitHub and move the folder out of `04_early_stage_and_ideas`

Only after task 2. `gh repo archive Laluboom/BudgetSorter`, then move the working copy out of
the active tiers, then update `_INDEX.md:58` — drop the "Most developed" framing and record
the retirement with the date, so the tier count (6) stays honest.

One check first: confirm the repo's visibility. The README describes a personal-finance
workflow and `.env.example` names `GeminiAPI` and `OCR_SPACE_API_KEY`. The history is clean
of actual data, so this is not urgent — but an archived repo cannot be edited, and deciding
public-vs-private afterward is more annoying than deciding it now.

---

### 4. `[CHORE]` Remove BudgetSorter from the daily review rotation

Retiring the repo does not stop the briefer from selecting it; the folder move probably does,
but confirm it rather than assuming. This run and the 2026-10-30 one both spent their budget
re-deriving the same five bugs in code that nobody intends to run — the 2026-10-30
`last_run.json` even says so in `next_review_note`, and the rotation ignored it because that
note is not a mechanism. Make it one, or verify the move is sufficient.
