# Structure-based profile HMM for Kunitz/BPTI domains (Pfam PF00014)

Laboratory of Bioinformatics 1 project — Amirhossein Heidari, Department of Pharmacy and Biotechnology (FaBiT), University of Bologna, December 2026.

A profile hidden Markov model of the Kunitz/BPTI domain, built from a structural alignment of experimentally solved domains and evaluated on UniProtKB/Swiss-Prot.

## Pipeline

1. **Structures:** RCSB PDB search for PF00014, resolution ≤ 3.5 Å, entity length 40–80 → 156 entries; entity-level cleaning (PF00014 on the entity, length, no declared mutations, ≥ 6 Cys) → 89 entities.
2. **Redundancy reduction:** MMseqs2 `easy-cluster --min-seq-id 0.95 -c 0.9 --cov-mode 1` → 18 representatives.
3. **Structural alignment:** mTM-align → Lcore 45, RMSD 0.93 Å, TM-score 0.878; outlier screen (average TM-score > 0.4, average RMSD < 2.0 Å) removed none.
4. **Profile HMM:** `hmmbuild` (HMMER 3.4) → 57 match states, eff_nseq 1.69.
5. **Benchmark:** Swiss-Prot release 2026_04; 366 positives (398 with PF00014, minus 32 near-identical to the seed) and 575,675 negatives; `hmmsearch --max --noali --tblout -Z 1000`.
6. **Threshold:** MCC-optimal E-value threshold from 1000 resampled stratified two-fold splits (geometric mean).

## Results

| | Value |
|---|---|
| E-value threshold | 1.45 × 10⁻⁵ (±1 log-SD: 4.96 × 10⁻⁶ – 4.26 × 10⁻⁵) |
| Cross-validated MCC (2000 test folds) | 0.9913 ± 0.0041 |
| Full data at threshold | MCC 0.9931, sensitivity 0.9891, precision 0.9972 (TP 362, FN 4, FP 1, TN 575,674) |
| ROC AUC | 0.99999988 |

## Files

| File | Content |
|---|---|
| `kunitz_project_final.ipynb` | Complete Colab notebook, with the outputs of the run reported here |
| `kunitz.hmm` | The profile HMM |
| `report.pdf` | Written report |

## Running it

Open the notebook in Google Colab and run the cells in order. It installs its own tools (MMseqs2, mTM-align, HMMER) and downloads all data from RCSB and UniProt; the large sequence files are not stored in this repository.

## Reproducibility note

The saved outputs come from the run of 30 November 2026 (Swiss-Prot release 2026_04, HMMER 3.4, mTM-align 20180725, MMseqs2 commit 84c56329). A new run may select different PDB entries as cluster representatives, because the order of the RCSB results and the MMseqs2 version are not fixed. In a rerun on 7 December 2026, 4 of the 18 proteins were represented by different PDB entries; the final MCC was unchanged (0.9931) and the threshold (1.36 × 10⁻⁵) stayed within the interval above. A later Swiss-Prot release will also change the benchmark sets slightly.
