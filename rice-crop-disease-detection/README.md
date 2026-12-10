# Rice Crop Disease Detection

**Status:** Proposed two-stage study; no model has been trained or validated.

Pair real field/leaf photographs with structured agronomic observations such as crop stage, cultivar, and weather. Stage 1 uses licensed secondary image/tabular data for preliminary analysis; Stage 2 collects primary field images and paired observations for local evaluation. Candidate methods include a pretrained vision model fused with a tabular encoder.

The goal is accessible crop-health decision support, not unverified treatment advice. See [proposal.md](./proposal.md), [the primary-data protocol](./data/primary/collection-protocol.md), and [the secondary-data register](./data/secondary/source-register.csv).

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
- **Guidelines:** Keep configs/seeds tracked, never commit raw or sensitive data, and treat all outputs as research prototypes rather than unverified agricultural treatment advice.