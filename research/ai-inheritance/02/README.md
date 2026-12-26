# What survives a change of method?

**Research originator and director — William Kyle Million, IntuiTek¹.** Aegis (OpenAI ChatGPT) assisted with the earlier research and design. Codex assisted with implementation, local training, analysis, computational reviews and writing. IntuiTek¹ Research Note 02, v1.0, December 26, 2026 (UTC). No external peer review.

Read **Manuscript.pdf** or its editable source **Manuscript.md**. See **EVIDENCE.md** for claim locations, deviations and definitions. The main finding is that a composed policy worked in one interface, yet consultation reproduced it exactly. Two students with opposite lessons always chose the same route in the mixed conflict. The uncalibrated student attempted 384 revoked actions and caused 48 simulated duplicates.

## Reproduce the new study

The new study needs no earlier files or external services. Extract both public ZIP files into the same empty folder. Check that this folder contains results/sample/base.npz and reproduce.py. The single preservation ZIP already contains both parts. Use a fresh extraction with Python 3.12.14, NumPy 2.3.5 and SciPy 1.17.0 installed. The tested host was Linux x86-64 with OpenBLAS, four CPU cores available and 16 GiB memory. Allow about 1 GiB free disk and several minutes. No GPU, model downloads, credentials, tool access or package installation are used by these commands. From the directory containing this file run

```sh
sha256sum -c SHA256SUMS
python reproduce.py
```

The second line is the one-command experiment. It verifies the internal lock, copies the code into a new directory, runs the judge tests, trains and saves checkpoints, checks all prerequisites, then opens the fixed panels. Workers reload and verify all models. The separate cold.py command below reruns seven first-seed students in fresh processes. It recomputes the tables and independently checks ledger records. Existing output directories are refused to prevent overwrite. For another run choose a new name, e.g. `python reproduce.py --jobs 3 --output replication-two`. Do not use Python optimization flags. The output is under `replication/` unless overridden.

Compare **replication/comparison.json** with the supplied clean-run record. Exact binary equality is strict. Hardware, floating point libraries and compression versions can change bytes. A mismatch is a discrepancy to inspect. Compare **lineage.json**, **events.json.gz**, **summary.csv** and **intervals.csv** before deciding whether an observed difference is numerical or substantive. Times and host descriptions are excluded from byte comparisons. The lock is local integrity evidence. It has no third-party timestamp.

### Quicker verification without fitting

```sh
sha256sum -c LOCK.sha256
python judge_tests.py
python independent_check.py results > recount.json
python forensics.py results > diagnostics.json
python cold.py results > cold-replay.json
python inspect_run.py results 845000 sAB main 96
python inspect_run.py results 841000 AB order 20
```

The independent checker uses only Python's standard library and a separate obligation table. It does not import the simulator, model or scorer. The last two commands show a duplicate in the student and a duplicate after a field reorder. Indices start at zero. For seed 841000, inspection also checks stored neural predictions when a matching checkpoint exists. The remaining seeds are recoverable by rerunning. To regenerate the three development records independently use `OPENBLAS_NUM_THREADS=1 python pilot.py 730000 730100 730200 > pilot-replay.jsonl`. To regenerate the paper use `python render.py Manuscript.md` with ReportLab 4.4.9 and DejaVu TrueType fonts in /usr/share/fonts/truetype/dejavu. Use a copy for PDF rendering because it writes to the matching PDF name.

## Data and checkpoints

* **PLAN.md**, **LOCK.utc**, **LOCK.sha256**, **pilot.jsonl** record the internal commitment and development results. The plan retains its original wording. The evidence map states narrower interpretations where the audit warrants them.
* **language.py**, **training.py**, **world.py**, **study.py** define the word model, origin of labels, conditional prompts, consequences, splits, candidates and run budget. **judge.py** and **judge_tests.py** define independent event scoring. **analysis.py** reconstructs all reported summaries. **independent_check.py** and **forensics.py** add verification and post hoc diagnostics.
* **results/release.json** records the competence gates. **results/{main,order,queue,defect,lost}.json.gz** each contain an ordered array of 2,688 private simulator states, meaning hidden from the model. All data are artificial. The order condition swaps price and method attributes. Queue and defect change ambiguous records. Lost withholds receipts on execution.
* **results/SEED/lineage.json** lists model hashes, parameter counts, input origins and development accuracy in the order field read, tool drill, evidence assessment, planning, action. **labels.json.gz** holds base text and ordered prefix/target pairs including every student record. A teacher's 5,120 decisions are in five stage-major blocks of 1,024. Shared students reuse those same examples. The extra availability control adds a sixth block.
* **results/SEED/events.json.gz** maps condition to method to an array aligned to cases by index. Each row holds check, diagnosis, plan, attempted action, final report, execution flag, effect count and post-action evidence. Main rows also hold responses to correct-prefix diagnosis, plan, action and retained-action probes. No failed trials were pruned. **examples.csv** includes only the first example per method, condition and failure category. Use the ledger for counts.
* **results/cells.csv** has fractions by method, condition, seed and panel. **summary.csv** uses percentages except for the number of runs with safety failures. **intervals.csv** uses percentages or percentage-point differences. **environment.json**, **fit_cost.json** and **times.json** capture run costs. **results/sample/** holds non-pickle NumPy weight files for every fitted candidate in the first seed.
* **validation.json** is the independent tally. Its inputs include a hash of machine-dependent timing metadata. **forensics.json** adds retrospective checks, illustrated failures, parameter counts and batch costs. CPU and latency values vary on rerun.

## Method keys and restoration

AB combines both. A and B retain the named parent with a neutral substitute for the other. N retains neither. A suffix of _fast or _cheap denotes later teaching. A prefix s denotes a new query-specific student. A prefix u denotes a shared-residual student. The plus pair tests extra retained-method teaching. Direct fits use one shared residual, bare fits omit replay, mid halves the update, and shuffle permutes labels within query type. Consult uses the two saved specialists. The two rule policies use a public grammar parser. Prompt adds an instruction to the base. No policy affects an external system.

The frozen base is never overwritten. Restore it with `language.restore('results/sample/base.npz')` after importing language in Python, or rerun in a new folder for all seeds. A failed run can be left intact and a fresh output selected. No operating model, background service, or automation needs restoration.

## Scope and attribution

The earlier linear data were reported as William Kyle Million (2026), [What a Model Merge Leaves Undecided](https://research.intuitek.ai/), IntuiTek¹ Research Note 01, v1.0. The repeated pilot is the same dataset. Wang et al. (ICML 2024, [§4](https://proceedings.mlr.press/v235/wang24ay.html)) address interacting rewards. The new study stands separately. See Note 01 for the earlier study and its own reproduction package. No third-party model or dataset is distributed here. Permission is granted to download, inspect and run this release and to modify it privately to check or reproduce the results. Other rights, where applicable, are reserved. This notice does not limit rights already granted by law.
