# Bangladesh AI/ML Research Portfolio

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

Proposed multimodal AI/ML research combining images with clinical, environmental, and agricultural data in Bangladesh.

## Projects

| Project | Research focus | Proposed approach |
|---|---|---|
| [Dengue Vector Habitat Risk Mapping](./dengue-vector-habitat-risk-mapping/) | Prioritize potential mosquito-breeding sites for inspection. | Site imagery and inspection data; vision, tabular, and fusion baselines. |
| [Diabetic Retinopathy Screening](./diabetic-retinopathy-screening/) | Explore clinician-reviewed screening support. | Retinal images and approved clinical features; retinal vision and tabular models. |
| [Flood Inundation Early Warning](./flood-inundation-early-warning/) | Support local flood assessment and preparedness. | Flood imagery and environmental observations; vision and temporal models. |
| [Neuro-Symbolic Tuberculosis Screening](./neuro-symbolic-tuberculosis-screening/) | Explore auditable screening support. | Chest X-rays and clinical features; vision, tabular, and clinician-reviewed rules. |
| [Rice Crop Disease Detection](./rice-crop-disease-detection/) | Support early crop-health assessment. | Field imagery and agronomic observations; vision, tabular, and fusion models. |

## Project status

These are research proposals and project scaffolds. No models have been trained or validated, and the ideas are not intended for clinical, public-safety, or agricultural decisions. See each project's `README.md` and `proposal.md` for its research question, protocols, and evaluation plan.

## Getting started

Choose a project above and read its documentation before using its notebooks or data. Each project has its own dependencies and setup instructions in its `README.md`.

## Research workflow

Each project follows a standard directory layout that reflects the end-to-end research process:

1. **Proposal & protocol (`proposal.md`, `data/`)**: Define the research question, data collection protocols, and secondary dataset registers.
2. **Configuration & experimentation (`configs/`, `notebooks/`, `experiments/`)**: Run exploratory analysis, baseline models, and multimodal fusion experiments using isolated environments.
3. **Evaluation & outputs (`results/`)**: Store evaluation metrics, figures, and experiment summaries.
4. **Reporting & dissemination (`reports/`, `presentations/`)**: Compile formal written reports and slide decks from validated findings.

## Tools & environment

Projects are built around a Python-based ML/research stack, with exact dependencies pinned per project in each folder's `requirements.txt`:

- **Core ML & data:** Python 3 (`venv`), PyTorch, `torchvision`, `scikit-learn`, `pandas`, `numpy`, `Pillow`
- **Visualization & notebooks:** `matplotlib`, `ipykernel` (Jupyter / VS Code)

## Reproducibility & guidelines

- **Isolate environments:** Create a dedicated `.venv` inside each project directory using its `requirements.txt` rather than sharing environments across projects.
- **Track configurations:** Keep hyperparameters, splits, and random seeds in `configs/` so experiments can be rerun consistently.
- **Protect data & provenance:** Never commit private, clinical, or third-party datasets to Git; document data sources, licenses, and collection protocols in `data/`.
- **Preserve safety & ethics:** Follow each project's validation plan and avoid using unvalidated prototypes for clinical, public-safety, or agricultural decisions.

## Contributing

Community contributions are welcome. Open an issue to discuss substantial changes before submitting a pull request. Please document dataset provenance and licensing, do not commit private or sensitive data, and preserve the projects' ethics and validation safeguards.

## License

Original code and documentation are available under the [MIT License](./LICENSE). Datasets, images, and other third-party materials are not covered by this license; follow their respective terms.
