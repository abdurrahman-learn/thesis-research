# Diabetic Retinopathy Screening

**Status:** Proposed two-stage study; no model has been trained or validated.

Pair retinal fundus photographs with approved, de-identified screening and clinical features. Stage 1 uses licensed secondary paired datasets for exploratory analysis; Stage 2 collects paired real-world data with clinical partners for local evaluation. Candidate methods include a pretrained retinal vision model and a tabular encoder with calibrated fusion.

The intended role is clinician-reviewed screening support, not diagnosis. See [proposal.md](./proposal.md), [the primary-data protocol](./data/primary/collection-protocol.md), and [the secondary-data register](./data/secondary/source-register.csv).

## Isolated environment

This project uses its own `.venv` directory and [requirements.txt](./requirements.txt); do not reuse another project's environment or install its dependencies globally. From this directory, create and populate the environment with:

```text
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

On Windows, use `py -m venv .venv` and `.venv\Scripts\python -m pip install -r requirements.txt`. In VS Code, select this project's `.venv` interpreter for its notebooks. The generated environment is ignored by Git.

## Workflow & structure

1. **Proposal & data protocols (`proposal.md`, `data/`):** Review the study design, [primary-data protocol](./data/primary/collection-protocol.md), and [secondary-data register](./data/secondary/source-register.csv).
2. **Configs & notebooks (`configs/`, `notebooks/`, `experiments/`):** Run Stage 1 (secondary) and Stage 2 (primary) notebooks (`01` through `04`) using `configs/stage-1-secondary.yaml` and `configs/stage-2-primary.yaml`.
3. **Results & reporting (`results/`, `reports/`, `presentations/`):** Record metrics and figure indices under `results/`, then compile findings into `reports/ieee-paper.tex` and the `presentations/` outlines.

## Tools & guidelines

- **Tools:** Python 3 (`venv`), PyTorch, `torchvision`, `scikit-learn`, `pandas`, `numpy`, `Pillow`, `matplotlib`, and `ipykernel` (Jupyter / VS Code), pinned in [requirements.txt](./requirements.txt).
- **Guidelines:** Keep experiments reproducible via `configs/` and `experiments/`, do not commit raw or sensitive data, document dataset provenance, and treat all outputs as research prototypes rather than clinical decisions.