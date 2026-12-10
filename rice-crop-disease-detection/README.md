# Rice Crop Disease Detection

**Status:** Proposed two-stage study; no model has been trained or validated.

Pair real field/leaf photographs with structured agronomic observations such as crop stage, cultivar, and weather. Stage 1 uses licensed secondary image/tabular data for preliminary analysis; Stage 2 collects primary field images and paired observations for local evaluation. Candidate methods include a pretrained vision model fused with a tabular encoder.

The goal is accessible crop-health decision support, not unverified treatment advice. See [proposal.md](./proposal.md) and [data/README.md](./data/README.md).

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

1. **Proposal & data (`proposal.md`, `data/`):** Review study design, [data guidelines](./data/README.md), and [image-manifest.csv](./data/image-manifest.csv).
2. **Notebooks (`notebooks/`):** Run staged notebooks `01`–`04` (see [notebooks/README.md](./notebooks/README.md)).
3. **Dissemination (`reports/`, `presentations/`):** Compile findings into [reports/ieee-paper.tex](./reports/ieee-paper.tex) and `presentations/` outlines.

## Stack & guidelines

- **Stack:** Python 3, PyTorch, `torchvision`, `scikit-learn`, `pandas`, `numpy`, `Pillow`, `matplotlib`, `ipykernel` ([requirements.txt](./requirements.txt)).
- **Guidelines:** Record data versions, splits, and seeds in notebooks; never commit raw or sensitive data; treat all outputs as research prototypes rather than unverified agricultural treatment advice.