# Experimental handoff — BBH prompting project

Source: executed `BBH_Project2_Academic_Final (1).ipynb`, uploaded diagnostic exports and final 2B/4B JSONL files. Observed run ID: `626fca16c39ff2fc070c6e8b000cd2ccfadd9446b0dafb122690b62b984acf41`.

This directory is a **partial archive of the completed generation run**, not a complete resumable run directory or a submission-ready bundle. It preserves the exact prompts and available evidence. The final 9B raw checkpoint, original run manifest, cached dataset, merged raw results and full judged results were not supplied. Obtain them from the original Colab run directory; do not generate a replacement manifest or reuse the older 51-row 9B checkpoint.

## Contents

- `prompts.md`: exact runtime prompt specification (also copied at repository root for the assignment).
- `results_qwen3.5-2b.jsonl`, `results_qwen3.5-4b.jsonl`: 250 records each, verified run ID and full key coverage. The 800 raw generations for the four core techniques match `generation_diagnostics.csv`.
- `evaluation_diagnostics.csv`: as exported; contains judge-based metrics that are provisional pending resolution of the conflicts.
- `judge_failure_conflicts.jsonl`, `judge_numeric_disagreements.jsonl`: two explicit failure cases requiring review; original verdicts preserved.
- `prompting_diagnostics/`: 600 core-technique predictions, 1,200 generations, extraction and voting summaries, paired policy changes, and 17 unfilled blinded extraction-review rows. `policy_summary.csv` was regenerated using the notebook's own summarizer from the uploaded per-instance diagnostics, with paired changes checked against the existing export. The 9B diagnostics are available but the original 9B checkpoint was not supplied.

## Numerical results (not final judge-based grades)

| Technique | 2B | 4B | 9B |
|---|---:|---:|---:|
| zero-shot | 48% | 56% | 52% |
| few-shot | 34% | 46% | 42% |
| cot | 86% | 90% | 96% |
| self-consistency | 82% | 96% | 98% |

## Before final submission

1. Retrieve the original `run_manifest.json`, `object_counting.json`, final `results_qwen3.5-9b.jsonl` (250 records), `raw_results.jsonl` and `judged_results.jsonl` (750 records each). Verify their run ID and provenance. Do not mix with preliminary results.
2. Complete blind extraction and judge annotation independently. Annotation keys are withheld from this archive; use them only after annotations are finished. Do not fabricate human labels.
3. Resolve the two judge conflicts with the responsible colleague and regenerate the final `results.xlsx` and required accuracy-versus-model-size plot. Final export was blocked in the executed notebook; no final Excel is supplied here.
4. Keep PAL and judge decisions unchanged in this handoff. The group should agree on any further corrections. Freeze the experimental protocol and record changes.
5. Finalize the three-page report, presentation and submission ZIP. This archive is for repository handoff, not final submission.

The executed notebook is included at the project root. The executed notebook has inference switches enabled; rerunning it is not required to inspect these files. Avoid running model generation until the complete original run directory has been restored. Do not commit credentials, runtime caches or personal files.
