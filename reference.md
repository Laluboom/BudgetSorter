# Reference — BudgetSorter

_Last refreshed: 2026-12-21 — verdict: **RETIRE** (held from 2026-12-09)_

## Purpose
Intended: sort personal spending into categories from two sources — Revolut CSV exports and
photographed receipts (OCR.space) — then summarise and forecast. Actual: two overlapping
statement-summary scripts and a four-file receipt-OCR experiment. **Nothing categorises
anything.** The "sorter" in BudgetSorter was never written.

## Why RETIRE (held, unchanged reasoning plus one new fact)
1. **Nearly seven months without a human.** Last human-authored commit `4892a79`,
   2026-05-30. Everything after is automation — the LaluPi sync bot, three daily reviews,
   two doer runs. Both doer runs delivered their unblocking task; neither was followed by
   any human change.
2. **The salvageable half's approach is obsolete.** Receipt line-item extraction was always
   the only novel part. `Recipt_Budget/OCR_Parsing.py:45-107` implements it as a regex
   ladder — decimal-at-end-of-line prices at `:59`, a hand-maintained `ignore_keywords` list
   at `:66`, largest-number-near-"total" wins at `:90-93`. A vision model does this in one
   call from the photo. The code is not the asset; the one-sentence idea is.
3. **The statement half duplicates its own data source.** Input is a Revolut export, and the
   Revolut app already shows merchant totals, categories and monthly trend.
4. **New this run: the wind-down is stalled on scope, not on will.** None of the four
   2026-12-09 tasks ran. Three of them write outside this repo (GitHub settings, the parent
   directory, `_INDEX.md`, `_agents/IDEAS.md`) and the doer runs with cwd set to the repo
   (`_agents/doer.py:544`). Only the README flip is automatable from here.

## Stack
Python 3 — pandas, numpy, matplotlib, scikit-learn, requests, python-dotenv, opencv-python,
google-generativeai. All unpinned (`requirements.txt`). Not executable in this environment:
`pandas`/`sklearn` are not importable and `python3 -m venv` fails (no `ensurepip`).

## Entry Points (for the record; do not expect correct output)
```bash
pip install -r requirements.txt
python3 csv_statement_analysis.py     # summary + 3-month forecast + blocking plt.show()
python3 Plot_csv.py                   # plots only; no main(), runs on import
# BUDGETSORTER_STATEMENT_CSV=/path/to/export.csv overrides the committed sample
cd Recipt_Budget && python3 OCR_Parsing.py   # needs receipt .jpegs not present in the repo
```

## Files — 593 lines, over half duplicate or dead
- `csv_statement_analysis.py` (128) — load/filter, monthly+weekly breakdown, LinearRegression
  forecast, dead `run_ai_model()` Gemini helper at `:118-123`
- `Plot_csv.py` (83) — plotting-only variant of the same analysis, entirely at module level
- `sample_statement.csv` — 15-row synthetic Revolut export (added 2026-09-22, never used).
  **Worth salvaging**; still exists only here.
- `Recipt_Budget/OCR_Parsing.py` (149) — OCR.space upload → regex parse → `receipt_log.csv`
- `Recipt_Budget/trial.py` (151) — near-duplicate of the above, plus a JSON response cache
- `Recipt_Budget/main.py` (54) — has never produced output (see below)
- `Recipt_Budget/img_crp.py` (28) — unrelated Harris-corner experiment on a missing image
- `README.md` — still says "parked as of 2026-10-30"; `todo.md` task 1 fixes that

## Confirmed Issues
Derived by replaying the pipeline's arithmetic over `sample_statement.csv` with stdlib `csv`:
`Plot_csv.py:23` prints "Total Spent: £7129.69" where real debit spend is £370.31;
`csv_statement_analysis.py:44` `.abs()`-es Amount and the filter at `:46` misses salary, so
the three £2500 TOPUP rows count as spend — monthly totals 2587.69/2628.08/2573.24/41.30,
slope −769.40, and `:103-104` prints £34.07, −£735.33, −£1504.73 as *predicted spending*;
`:63-69` labels the forecast a month early; `:17-31` group by `Description` (9 distinct
merchants in 15 rows) while calling the result a category.
`Recipt_Budget/main.py:28` reads `ParsedResults_3`, a key OCR.space does not return, so it
always falls through to the error print at `:38-40`.
`OCR_Parsing.py:118` and `trial.py:119` write different headers to one `receipt_log.csv`;
`OCR_Parsing.py:125` writes the literal `"VARIES"` where per-item price belongs.
These are **not** being fixed — they are the evidence this code was never run.

## Security Notes
- History is clean: the only data files ever committed are `sample_statement.csv` and an
  early `last_run.json`. No bank exports, no receipt images, no `.env`.
- `.gitignore:25-45` is why — blanket `*.csv`/`*.jpeg`/`*.xlsx`/`*.db` with one narrow
  negation at `:30`. **Worth salvaging.**
- `Recipt_Budget/OCR_Parsing.py:11` and `trial.py:11` fall back to the OCR.space
  `"helloworld"` demo key when `OCR_SPACE_API_KEY` is unset.
