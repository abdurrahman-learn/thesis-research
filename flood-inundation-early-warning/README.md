# Flood Inundation Early Warning

**Status:** Proposed two-stage study; no model has been trained or validated.

Pair flood-scene images with structured rainfall, water-level, terrain, and exposure observations. Stage 1 uses licensed secondary imagery and sensor tables; Stage 2 uses safely collected real-world field images and paired measurements. Candidate methods include an Earth-observation image encoder and a temporal tabular model.

The goal is locally evaluated planning support that complements official warnings. See [proposal.md](./proposal.md), [the primary-data protocol](./data/primary/collection-protocol.md), and [the secondary-data register](./data/secondary/source-register.csv).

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
- **Guidelines:** Keep experiments reproducible via `configs/` and `experiments/`, do not commit raw or sensitive data, document dataset provenance, and treat all outputs as research prototypes rather than official public-safety warnings.