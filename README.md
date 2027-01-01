# Solved Once Is Not Solved

Anonymous code and derived data for *Auditing Correct-Trajectory Enrollment in Token-Level Recovery Diagnostics*.

## Quick start

Extract the complete archive. From the directory containing `pkg/`, run

```bash
python pkg/code/recompute/verify_core.py
```

From inside `pkg/`, run `python code/recompute/verify_core.py`. The CPU check
requires Python 3.10+ and NumPy. It runs offline without model weights, a GPU,
a Parquet reader or the original workspace. It reads the files in place.
Keep the original byte encoding and line endings when extracting the archive.

The first step checks file sizes and SHA-256 hashes against
`MANIFEST_sha256.txt`. A successful run ends with

```text
PASS: core results, nested contrasts, site replications and DAPO cells verified.
```

## Results covered by the CPU check

| Paper location | Inputs in this package | Computation |
|---|---|---|
| Table 1, DAPO rows | Integer measurements and candidate positions | Eight model/pool cells, including the 0.6B counts 4/55 and 11/19 for seed 0, 36/215 and 48/148 for seed 1 |
| Table 2, historical AIME rows | Per-sample grades, candidates and problem IDs | Two primary D and E contrasts and their 95% intervals |
| Table 19 | Success-rate records linked to the paired problems | Secondary stratum where both rates are at least 0.6 |
| Table 20 | The same paired records, resampled jointly | Complement and mid-success groups, full-minus-high D and its nested interval |
| Table 21 | Candidate tokens and per-sample grades | Original-token counts and non-equal-token D and E |
| Tables 22–23 | Task manifests linked to grade shards by hash | Weak-by-strong generation hardware and same-/cross-hardware subsets |
| Table 24 | Per-problem arm rates at two sites and the recomputed frozen baseline | D, E, intervals, changes from baseline and weak-model control means |
| Table 25 | DAPO problem-level indicators and far-position counts | Joint G1b minus G1a intervals, valid draws and contributor counts |

For the historical AIME comparisons, D is strong minus weak forced recovery.
E is the between-model control gap minus D. Each position has equal weight
within its problem. Each paired problem then has equal weight. The registered
0.15 decision threshold applies to primary D. The two models share problem IDs
and can use different spines, positions and candidate tokens.

The nested contrast in Table 20 is descriptive. Each of 10,000 bootstrap draws
(seed 20261126) samples from the complete paired set. The high-success mean
uses only the eligible members of that same draw, including their multiplicities.
This preserves dependence between the full and nested samples.

For Table 24, the two `data/recompute/site_*_per_problem.csv` files contain
exact fractional rates and position counts for 83 paired problems each.
Columns `rf_w`, `rc_w`, `rf_s`, `rc_s` denote forced/control rates for the
weak/strong model. Columns `n_far_w` and `n_far_s` count far positions.
The check verifies the paired IDs and counts against the frozen comparison,
recomputes both estimates and 95% percentile intervals from these rates, and
compares them with the archived summaries. The two sites use the same
189 weak-model and 173 strong-model positions. Site-level per-sample grades
were checked during packaging. Public recomputation starts from problem rates.
The registered replication criterion compares the sign of D and an absolute
change of at most 0.05. E and its changes are descriptive.

## Files and scope

- `REGISTERED_RULES.md` summarizes the decision rules and separates registered
  and post-hoc analyses. The identifying registration ledger is withheld.
- `code/recompute/verify_core.py` is the portable entry point.
- `data/recompute/` holds the compact DAPO inputs and site tables.
  The DAPO measurement table preserves the original integer success counts
  and all 16 trials per row. The 4B seed-1 segment-c provenance records the
  original 233 indices and the corrected 235-index mapping. The 8B seed-1
  records include all 89 measurements from segment b. This last cell combines
  measurements across hardware, including H20 and RTX A6000. Segment names
  identify measurement batches, not individual generation machines.
- `data/tables/`, `data/grades/` and `data/lists/` contain derived tables,
  grade records and sampling lists. `F_i` counts candidate positions at least
  6,000 tokens before the first boxed answer in the mathematics tasks.
- `derived/confirmatory/` includes primary results, task manifests and site
  summaries. `derived/closure_1224/` includes supporting analyses and errata.
- `code/pipeline/` and `code/analysis/` contain archived generation, grading
  and analysis code. Some scripts retain legacy paths and input contracts.
  References to files outside this release document the original experiments.
  The portable entry point covers the results listed above.
- `figures/` contains the figures used in the paper.
- `MANIFEST_sha256.txt` lists the packaged files, byte sizes and SHA-256
  hashes. Its provenance section records source hashes where available.
  Historical hashes inside archived reports refer to their original inputs.

The supplement excludes raw model continuations, complete spine texts,
benchmark problem statements, model weights and internal coordination logs.
Use the public benchmark and model releases for new generation runs.
The package supports statistical recomputation within the scope listed above.
It does not independently regrade every original generation or reproduce
every historical analysis. Some archived scripts and reports are in Chinese.
