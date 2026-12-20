---
name: screening-report
description: Generate or audit the PTGS2 virtual screening report from project files, checking counts and compound IDs before making claims.
---

# Screening report instructions

Use the project root as the base for all relative paths. Read the actual result files before writing. Do not rely on chat history, expected values below, or previously generated prose when a result file is available.

## Required inputs

Read these files when present:

- `experiment/ro5_audit.csv`, `experiment/ro5_counts.csv`
- `experiment/scaffold_groups.csv`, `experiment/scaffold_representatives.csv`, `experiment/scaffold_counts.csv`
- `experiment/model_screen_all.csv`, `experiment/model_screen_kept.csv`, `experiment/screened_candidates.csv`, `experiment/model_screen_metrics.txt`, `experiment/screening_counts.csv`
- `experiment/docking_5IKQ/docking_all_candidates.csv`, `experiment/docking_5IKQ/docking_scores.csv`, `experiment/docking_5IKQ/docking_summary.csv`, `experiment/docking_5IKQ/docking_failures.csv`, `experiment/docking_5IKQ/docking_run_info.txt`
- `experiment/docking_5IKQ/docked_poses.sdf` when discussing poses or docking scores
- `redocking_5IKQ/JMS_redocking.log` and `redocking_5IKQ/JMS_redocked.sdf` when discussing redocking validation

If a requested claim depends on a missing file, stop that part of the report and name the missing file. Never fill missing results from memory.

## Mandatory count and ID checks

Before drafting, calculate the counts from the CSV files and compare them with their count summaries. Current recorded values are checksums to catch stale or mismatched files; the files remain authoritative:

- ChEMBL records: 2,897,819; deterministic sample: 512; valid unique structures: 512.
- Ro5 pass (at most one violation): 453; excluded for more than one violation: 59.
- Bemis–Murcko groups: 442; selected representatives: 450. Singleton groups keep their only member; groups with multiple members keep at most three, selected by fewer Ro5 violations then ChEMBL ID.
- ESOL solubility model input: 450; predicted logS `>= -4`: 125; excluded: 325.
- GNINA input candidates: 125; 3D preparation failures: 1 (`CHEMBL3742157`); docked IDs with poses: 124; output poses: 1,116 (9 per docked ID).

Verify these set relations, not just the totals:

1. The `representative_selected` IDs in `ro5_audit.csv` equal the IDs in `scaffold_representatives.csv`.
2. IDs in `model_screen_kept.csv` equal IDs in `screened_candidates.csv` and the 125 rows in `docking_all_candidates.csv`.
3. `docking_scores.csv` IDs equal the 124 successful `docking_all_candidates.csv` IDs.
4. The one preparation failure is present in `docking_failures.csv`, and every input ID is either docked or explicitly failed. No ID may be missing or duplicated.
5. The pose count is checked from `docked_poses.sdf`; do not assume nine poses per compound without checking.

If any count, ID set, duplicate check, or summary disagrees, stop. Do not write a final report. State the conflicting files and values and request correction of the data or code.

## Model and docking interpretation

- The solubility model is the Delaney ESOL MLP described in `model_screen_metrics.txt`; state its held-out scaffold-split MAE and the `predicted logS >= -4` rule from that file.
- No PTGS2-specific activity model was run in this project. State that target activity was not evaluated; do not call these predicted PTGS2 actives.
- ADMET coverage is incomplete. The supplied prediction file matched only one of the 125 shortlisted IDs; 124 were unavailable. Do not describe the zero recorded high-risk flags as evidence that the candidates are safe.
- For GNINA, report affinity and CNN pose score separately. Lower affinity is preferred by that scoring function; higher CNN pose score is preferred. Do not add or average these scores, and do not call either experimental binding affinity, efficacy, or clinical benefit.
- Identify the selected receptor as human PTGS2, PDB 5IKQ, chain A with COH retained. State that the box was generated from the JMS co-crystal ligand coordinates with a 4 Å buffer, as recorded in the run information.
- Report the selected pose rule and GNINA version/settings from `docking_run_info.txt`. Note input preparation failures and any material GNINA warnings recorded in the log.
- Treat docking results as computational prioritization only. Do not infer selectivity, safety, therapeutic effect, or suitability for treating dysmenorrhea from docking scores alone.

## Scientific evidence and report output

Use directly verified source URLs for the disease, target, protein function, and PDB structure. If those URLs have not been saved in project evidence files or cannot be verified, stop the scientific evidence section and name what is missing. Do not invent citations or treat an AI response as a source.

When asked to create the report, save it to `report/final.docx` unless the user specifies another format or path. Include a concise methods flow, stage counts, model inputs/outputs and limitations, top docking candidates with both score types, failure records, and the experimental follow-up needed. Cite the result filenames and keep all claims traceable to them.

