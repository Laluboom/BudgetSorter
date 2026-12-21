# BudgetSorter — daily review, 2026-12-21

**Verdict: RETIRE** (held from 2026-12-09). No browser check — this is a pair of Python
scripts, nothing to serve.

## What I looked at

All six Python files, `README.md`, `requirements.txt`, `.gitignore`, `.env.example`, the
three prior reviews' notes, and the full commit history with authorship. I also read three
things outside the repo to check whether the last review's wind-down had actually started:
`_INDEX.md:58`, `_agents/IDEAS.md`, and `_agents/config.json`.

## What I found

The last review set a RETIRE verdict and wrote four wind-down tasks. **Twelve days later,
none of the four have been executed.** I checked each one rather than assuming:
`README.md:16` still says "parked as of 2026-10-30"; the folder is still in
`04_early_stage_and_ideas` and `_INDEX.md:58` still calls this repo "Most developed";
`_agents/IDEAS.md` has no mention of BudgetSorter, receipts, or the vision-model finding;
and the rotation selected this repo again today. The only commit since is `20be885` — that
review's own notes. `sample_statement.csv`, nominated for salvage twice now, still exists at
exactly one path.

The useful part is *why*. Three of the four tasks write outside this repository — GitHub repo
settings, the parent directory, `_INDEX.md`, `_agents/IDEAS.md`, the salvage destination. The
doer runs with its working directory set to the repo (`_agents/doer.py:544`), and this review
agent is hard-scoped to the repo path; an `ls` of `_agents/` was refused outright this run. So
the only wind-down task any automation here can complete is the README flip. The retirement is
not stalled on judgement — it was decided — it is stalled because nothing in the loop has the
reach to finish it. It needs one human at a shell for about ten minutes.

I also closed an open question the last two reviews left hanging. Both asked whether removing
the repo from the rotation needed a separate step beyond moving the folder. It doesn't:
`_agents/config.json` has no per-repo skip or exclude key and no BudgetSorter entry at all —
selection enumerates the tier directories. The move *is* the mechanism, which collapses four
tasks into three real ones. Worth noting alongside that: the 2026-12-09 run set `next_review`
to 2026-12-19 and the rotation fired on the 21st, so that field doesn't drive scheduling
either.

One correction to the tier's own framing. `_INDEX.md:58` is currently the strongest argument
against retiring this repo and it is wrong. Of 593 lines across six files, `trial.py` (151)
near-duplicates `OCR_Parsing.py`, `main.py` (54) has never produced output (it reads
`ParsedResults_3` at `:28`, a key OCR.space does not return), `img_crp.py` (28) is an
unrelated Harris-corner experiment on a missing image, and `Plot_csv.py` (83) overlaps
`csv_statement_analysis.py`. It is the biggest repo in the tier the way a stack of photocopies
is a long document.

In fairness to the code: `Recipt_Budget/` is genuinely hand-written, not scaffolding — all four
files landed in the initial commit at 372 lines. That is why the receipt half kept getting
called "the only novel part." But the implementation is a regex ladder over OCR text
(`OCR_Parsing.py:45-107`: decimal-at-end-of-line prices, a hand-maintained `ignore_keywords`
list, largest-number-near-"total" wins), and that approach is superseded by a single
vision-model call on the photo. The idea survives; the code doesn't.

## What I'm proposing

Three wind-down tasks plus the archive, ranked, with the README flip as the quick win because
it is both the cheapest and the only one automation can land. Tasks 1 and 4 now carry an
explicit ordering constraint the last list left implicit — an archived GitHub repo cannot be
edited, so the README must push before `gh repo archive` runs.

I did not carry the bug list forward again. The forecast really does print −£735.33 and
`Plot_csv.py` really does report £7129.69 against £370.31 of actual spend; both stay recorded
in `reference.md` as evidence the code was never executed. Fixing them would be work spent
making a retired tool slightly less wrong.

I could not confirm the GitHub archive state or the repo's visibility — the `gh repo view`
call was declined by the permission gate, so both are unknown rather than "not done."
