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

## Status

These are research proposals and project scaffolds. No models have been trained or validated, and outputs are not intended for clinical, public-safety, or agricultural decisions. See each project's `README.md` and `proposal.md` for details.

## Structure & workflow

Each project follows a minimal, standard layout:

1. **Proposal & data (`proposal.md`, `data/`):** Research design, data documentation, and image manifests.
2. **Notebooks (`notebooks/`):** Staged Jupyter notebooks (`01`–`04`) for data audit, preliminary analysis, development, and held-out evaluation.
3. **Dissemination (`reports/`, `presentations/`):** IEEE paper drafts and presentation outlines.

## Tools & setup

- **Stack:** Python 3 (`venv`), PyTorch, `torchvision`, `scikit-learn`, `pandas`, `numpy`, `Pillow`, `matplotlib`, `ipykernel`
- **Setup:** Each project uses its own isolated `.venv` and `requirements.txt`. See the target project's `README.md` before running notebooks.

## Guidelines & contributing

- **Reproducibility:** Record data versions, splits, and random seeds inside the notebooks.
- **Data & safety:** Never commit private, clinical, or third-party datasets; document provenance and preserve validation safeguards.
- **Contributions:** Open an issue to discuss substantial changes before submitting a pull request.

## License

Original code and documentation are available under the [MIT License](./LICENSE). Datasets, images, and other third-party materials are not covered by this license; follow their respective terms.

## Contact

For questions or collaboration inquiries, contact [learn.abdurrahman@gmail.com](mailto:learn.abdurrahman@gmail.com).
