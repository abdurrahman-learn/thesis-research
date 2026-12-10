# Flood Inundation Early Warning

**Status:** Proposed two-stage study; no model has been trained or validated.

Pair flood-scene images with structured rainfall, water-level, terrain, and exposure observations. Stage 1 uses licensed secondary imagery and sensor tables; Stage 2 uses safely collected real-world field images and paired measurements. Candidate methods include an Earth-observation image encoder and a temporal tabular model.

The goal is locally evaluated planning support that complements official warnings. See [proposal.md](./proposal.md), [the primary-data protocol](./data/primary/collection-protocol.md), and [the secondary-data register](./data/secondary/source-register.csv).

## Setup

Create an isolated `.venv` in this directory (select it as the notebook kernel in VS Code):

```bash
# macOS / Linux
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt

# Windows
py -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

## Workflow

1. **Proposal & data (`proposal.md`, `data/`):** Review study design, [primary protocol](./data/primary/collection-protocol.md), and [secondary register](./data/secondary/source-register.csv).
2. **Experiments (`configs/`, `notebooks/`, `experiments/`):** Run notebooks `01`–`04` with `configs/stage-1-secondary.yaml` and `configs/stage-2-primary.yaml`.
3. **Outputs (`results/`, `reports/`, `presentations/`):** Log metrics under `results/` and compile into `reports/ieee-paper.tex` and `presentations/`.

## Stack & guidelines

- **Stack:** Python 3, PyTorch, `torchvision`, `scikit-learn`, `pandas`, `numpy`, `Pillow`, `matplotlib`, `ipykernel` ([requirements.txt](./requirements.txt)).
- **Guidelines:** Keep configs/seeds tracked, never commit raw or sensitive data, and treat all outputs as research prototypes rather than official public-safety warnings.