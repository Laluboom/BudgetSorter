# TODOs — BudgetSorter

_Verdict: **RETIRE** (held, second consecutive). See `reference.md` for the reasoning._

This is a wind-down list, not a backlog. Nothing below improves the code.

**What changed since 2026-12-09: nothing, and that is the finding.** The last review set a
RETIRE verdict and wrote four wind-down tasks. Twelve days later, zero have been executed —
verified, not assumed: `README.md:16` still reads "parked as of 2026-10-30", the folder is
still in `04_early_stage_and_ideas`, `_INDEX.md:58` still calls this repo "Most developed",
`_agents/IDEAS.md` contains no mention of BudgetSorter or receipts, and the only commit since
is `20be885`, the review's own notes. The rotation then selected this repo again today — which
is precisely the cost the retirement was supposed to stop. This review is that cost.

**Why it didn't happen, concretely.** Three of the four tasks require writes *outside* this
repository — the GitHub repo settings, the parent directory, `_INDEX.md`, `_agents/IDEAS.md`,
and the salvage destination. The doer runs with its working directory set to the repo
(`_agents/doer.py:544`), and the review agent is hard-scoped to the repo path (an `ls` of
`_agents/` was refused this run). So the only task any automation here can finish is the
README flip. The rest needs a human at a shell, once, for about ten minutes. Stating that
plainly is more useful than re-ranking the same list a third time.

The bug list is still deliberately **not** carried forward. The forecast really does print
−£735.33 and `Plot_csv.py` really does report £7129.69 against £370.31 of actual spend. They
remain recorded in `reference.md` as evidence the code was never executed — which is the
argument for retiring it, not a repair queue.

Tasks 1 and 4 have an ordering constraint: an archived GitHub repo cannot be edited, so the
README flip must land and push before the archive.

---

### 1. `[QUICK WIN ~15min]` `[DOCS]` Flip the README from parked to retired

`README.md:16-17` reads **"Status: parked as of 2026-10-30."** Change it to retired as of
2026-12-21 and add one line of reason: no human-authored commit since `4892a79`
(2026-05-30), and the OCR-then-regex receipt parsing the repo exists to implement has been
superseded by single-call vision-model extraction.

Still ranked first, and still the only item automation can actually complete. Once the folder
moves and GitHub shows an archive banner, the README is the only place a human — or the next
reviewer, who will not read `last_run.json` — learns *why* rather than just *that*.

---

### 2. `[CHORE]` Take the three things worth keeping out, before anything moves

Two file copies and one sentence:

- **`sample_statement.csv`** — 15 synthetic rows with the genuine Revolut export header
  (`Type,Product,Started Date,Completed Date,Description,Amount,Fee,Currency,State,Balance`),
  correct sign convention, mixed debits/credits, two friend-transfer rows. Any future repo
  touching a bank CSV wants this fixture and will otherwise hand-write it again. Copy it
  somewhere findable — **not** into the archive. Confirmed still unsalvaged: a search for this
  filename elsewhere under `~/repos` finds only this copy.
- **`.gitignore:25-45`** — the personal-finance block: blanket `*.csv`, `*.jpeg`, `*.xlsx`,
  `*.db` with one narrow negation for the single safe fixture at `:30`. That pattern is why
  this repo's history is clean of real financial data. Reuse it verbatim.
- **One line in `_agents/IDEAS.md`** — item-level spend tracking from receipt photos, because
  no bank export gives you line items. Record the finding that kills the old approach: do it as
  one vision-model call on the image, not OCR-then-regex. Note the dead end too — the
  statement half duplicates what the Revolut app already shows from the same export, so a
  revival should not rebuild it. (Verified today: `IDEAS.md` has no matching entry, so this
  idea currently survives nowhere outside this repo's own markdown.)

Everything else in the tree is a copy, dead, or wrong.

---

### 3. `[CHORE]` Move the folder out of `04_early_stage_and_ideas` — the move *is* the de-rotation

Only after task 2. The previous review listed "remove from the daily review rotation" as a
separate fourth task and asked someone to "verify the move is sufficient." It is: checked
`_agents/config.json` this run and there is no per-repo skip or exclude key and no BudgetSorter
entry anywhere in it — selection enumerates the tier directories. Moving the folder is therefore
the whole mechanism, and no config edit is needed. That collapses the old task 4 into this one.

Then update `_INDEX.md:58`: drop the "Most developed" framing and record the retirement with
the date, so the tier count stays honest. That line is currently the single strongest argument
*against* retiring this repo, and it is wrong — of 593 lines across six files, `trial.py` (151)
near-duplicates `OCR_Parsing.py`, `main.py` (54) has never produced output, `img_crp.py` (28)
is an unrelated Harris-corner experiment, and `Plot_csv.py` (83) overlaps
`csv_statement_analysis.py`. It is the biggest repo in the tier the way a stack of photocopies
is a long document.

---

### 4. `[CHORE]` Archive on GitHub, after task 1 has pushed

`gh repo archive Laluboom/BudgetSorter`. Check visibility first — the README describes a
personal-finance workflow and `.env.example` names `GeminiAPI` and `OCR_SPACE_API_KEY` (empty
values only; the history is clean of real data, so this is tidiness, not urgency). I could not
confirm the current archive state or visibility this run: the `gh repo view` call was declined
by the permission gate, so treat both as unknown rather than as "not archived."
