# Certavar
*Repository: betalactamase-mutation-benchmark*


An open-source tool and benchmark for estimating which single amino-acid
substitutions an antibiotic-resistance enzyme (β-lactamase) tolerates, and
for showing where that estimate can and cannot be trusted.

> **Status:** planning / early development (BIOHackathon 2027).
> No results yet. This README will be updated as the work progresses.

## Why this project

β-lactamases are enzymes that let bacteria break down β-lactam antibiotics.
New variants keep appearing. Experimental screens (deep mutational scanning,
DMS) have measured the effect of thousands of mutations in a few of these
enzymes, but most variants are never tested. We ask how far existing AI
models can fill that gap, and where they fail.

## Research question

Can a protein language model, combined with structural features, predict the
fitness effect of single mutations in β-lactamases, and how does its
reliability change across the protein?

### Hypotheses (written before looking at results)

1. **Tolerance:** model scores correlate with experimental DMS fitness.
2. **Distance:** accuracy decreases with distance from the active site.
3. **Rare gain-of-function:** known clinical resistance substitutions rank
   higher than random substitutions. *(Hardest; may fail.)*
4. **Transfer:** settings tuned on TEM-1 (class A) hold on VIM-2 (class B).

Success criteria and metrics (Spearman ρ, AUROC, bootstrap intervals,
position-grouped splits) are defined in `docs/analysis_plan.md` [TODO].

## Data

| Assay | Enzyme | What was measured | Variants | Source | Licence |
|---|---|---|---|---|---|
| [TODO] | TEM-1 | [TODO] | [TODO] | ProteinGym | [TODO] |
| [TODO] | VIM-2 | [TODO] | [TODO] | ProteinGym | [TODO] |

Notes [TODO: confirm in the ProteinGym reference file]:
- Some TEM-1 assays are near-duplicates and are not treated as independent.
- Each assay measures a specific antibiotic condition; results do not
  automatically transfer to other drugs or to the clinic.

## Methods (planned)

1. Baselines: BLOSUM62 and evolutionary conservation (from MSAs).
2. Zero-shot scoring with ESM-2 (masked-marginal log-likelihood ratio).
3. Structural features: pLDDT, solvent accessibility, distance to the
   catalytic site (AlphaFold DB models and PDB structures).
4. Evaluation against DMS data, stratified by distance from the active site.
5. Retrospective check on clinically observed variants (CARD / NCBI).
6. Confidence map and prioritisation report.

## Repository structure

```
data/        raw and processed data (with data sheet)
src/         analysis code
notebooks/   exploratory notebooks (Colab-compatible)
results/     tables and figures
docs/        analysis plan, data sheet, notes
```

## Getting started [TODO: planned, not yet available]

```
conda env create -f environment.yml
conda activate resistforecast
# commands to reproduce the analysis will be added here
```

## Limitations and responsible use

- Predictions are hypotheses, not proof of resistance. They do not replace
  laboratory testing.
- DMS data come from specific laboratory conditions; clinical emergence
  also depends on selection and epidemiology.
- Research use only. Not a diagnostic tool.
- The tool prioritises positions for experimental testing. It is not
  designed to generate resistant sequences, and we discuss dual-use
  risks with the organisers and mentors [TODO].

## Team

- [TODO: names / roles]
- Mentors: [TODO: scientific mentor, technical mentor]

## Licence

Code: MIT (see `LICENSE`). Third-party tools and datasets (ESM-2,
ProteinGym, AlphaFold DB, PDB) keep their own licences [TODO: check each].

## References

- ProteinGym: Large-Scale Benchmarks for Protein Design and Fitness
  Prediction. bioRxiv 2023, doi:10.1101/2023.12.07.570727
- Stiffler et al., Cell 160, 882–892 (2015) (TEM-1 DMS)
- Firnberg et al., Mol Biol Evol 31, 1581–1592 (2014) (TEM-1 DMS)
- Jacquier et al., PNAS 110, 13067–13072 (2013) (TEM-1 DMS)
- Deng et al., J Mol Biol 424, 150–167 (2012) (TEM-1 DMS)
- Chen et al., 2020 (VIM-2 DMS) [TODO: full reference]
- Dhakal, Acharya, Chand, bioRxiv 2026, doi:10.64898/2026.11.24.768893
  (preprint, not peer reviewed): ESM2 accuracy versus distance from the
  active site in β-lactamase DMS data.

## Acknowledgements

BIOHackathon 2027, Thessaloniki.
