# BudgetSorter — daily review, 2026-12-09

**Verdict: RETIRE.** Previous two reviews said REVIVE (2026-09-22) then PARK (2026-10-30).
This one closes it.

## What I looked at

All six Python files end to end — `csv_statement_analysis.py`, `Plot_csv.py`, and the four
in `Recipt_Budget/` — plus `sample_statement.csv`, `README.md`, `requirements.txt`,
`.gitignore`, `.env.example`, the previous `last_run.json`, full `git log` with authors, and
`_INDEX.md:53-64` for the tier framing. Not a web project, so no browser check.

`pandas` and `sklearn` are not importable here and `python3 -m venv` fails (no `ensurepip`
on 3.14.4), so I could not execute the scripts. Instead I replayed their arithmetic over the
committed fixture with stdlib `csv` and reproduced every number independently rather than
trusting the last review's figures.

## What I found

The bugs are real and I reconfirmed them. `Plot_csv.py:23` prints "Total Spent: £7129.69"
against £370.31 of actual debit spend, because it sums the Amount column unsigned and the
fixture contains three £2500 salary credits. `csv_statement_analysis.py:44` has the mirror
bug — `.abs()` on Amount, with an exclusion list at `:46` that filters friend transfers but
not salary — so the regression at `:60-61` fits a slope of −769.40 and `:103-104` prints
£34.07, −£735.33, −£1504.73 as *predicted spending*. The forecast is also labelled a month
early (`:67-69` month-ends from the last observed month while `:63-65` forecasts n, n+1, n+2).
Both of the only user-facing numbers this project produces are wrong by more than an order
of magnitude — which is mostly interesting as proof that nobody has ever run it.

But the bug list is not why I am retiring it, and I deliberately did not carry it into
`todo.md` as work. Three other things decide it.

First, the stall is now structural. The last human-authored commit is `4892a79` from
2026-05-30 — over six months. Every commit since is automation: the LaluPi sync bot, two
review-note commits, two doer commits. Both doer runs did their job. The 2026-09-22 review
said the blocker was the missing fixture; the fixture landed and was never used. The
2026-10-30 review said PARK with a "what would have to be true" list; none of it became
true. That review also set `next_review` to 2026-11-09, the rotation skipped it, and nothing
broke in the month since.

Second — and this is the new fact — the salvage argument no longer holds. Every review so
far has protected `Recipt_Budget/` as "the only novel part," because no bank export gives
you line items. True. But read what the implementation actually is: `OCR_Parsing.py:45-107`
is a regex ladder — prices must be a decimal at end of line (`:59`), a hand-maintained
`ignore_keywords` list (`:66`), and the grand total is the largest number on any line
containing the word "total" (`:90-93`). That is precisely the work a vision model now does
in one call directly from the photo. So the ~150 lines everyone has been preserving are the
part you would throw away first. The asset was never the code; it is one sentence of intent,
and a sentence does not need a repository.

Third, the size argument is an artifact. `_INDEX.md:58` calls BudgetSorter the most developed
repo in the tier at 587 LOC. I counted 593 across six files: `trial.py` (151) is a
near-duplicate of `OCR_Parsing.py`, `main.py` (54) reads `ParsedResults_3` — a key OCR.space
does not return, so it has never produced output — `img_crp.py` (28) is an unrelated
Harris-corner experiment on a missing image, and `Plot_csv.py` (83) overlaps
`csv_statement_analysis.py`. Over half the line count is duplicate, dead, or redundant.

One genuinely good thing: the history is clean. `git log --all --diff-filter=A` over
`*.csv`, `*.jpeg`, `*.png` and `*.json` shows only `sample_statement.csv` and an early
`last_run.json` — no bank exports, no receipt images, no `.env`. That is `.gitignore:25-45`
doing its job, and it means archiving is safe.

## What I am proposing

Four wind-down tasks, no code fixes. The quick win is flipping `README.md:16-17` from
"parked as of 2026-10-30" to retired, done first and alone, because once the folder moves
and GitHub shows an archive banner the README is the only place a human — or the next
automated reviewer, which will not read `last_run.json` — learns why rather than just that.

Then: salvage exactly three things before anything moves. `sample_statement.csv`, which has
the real Revolut export header and correct sign conventions and is a fixture any future
bank-CSV work would otherwise hand-write again. The `.gitignore:25-45` finance block, which
is the reason this history is clean and is worth reusing verbatim. And one line in
`_agents/IDEAS.md` carrying the idea plus both findings — do it as a vision-model call, and
don't rebuild the statement half, since Revolut's own app already shows it.

Then archive on GitHub (checking visibility first, since an archived repo cannot be edited),
move the folder out of `04_early_stage_and_ideas`, and fix `_INDEX.md:58`. Finally, take it
out of the daily rotation — the 2026-10-30 run already recommended exactly that in its
`next_review_note` and was ignored, because a note in a JSON file is not a mechanism. This
run and that one both spent their budget re-deriving the same five bugs in code nobody
intends to execute.
