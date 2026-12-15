# MARS-TB

**Multi-Scale Vision–Language Features and Anatomical Graph Reasoning for Tuberculosis Detection from Chest Radiographs**

This repository packages the MARS-TB research software, reproducibility tooling, reporting material, and the supplied
manuscript submission files. The project lead and repository maintainer is **Md Sanjid Khan**.

## Research scope

MARS-TB is a research framework for retrospective, image-level classification of chest radiographs as
tuberculosis-positive or tuberculosis-negative. The implementation combines:

- a ViT-B/16 image encoder with parameter-efficient LoRA adaptation;
- multi-scale vision–language features;
- dual-domain frequency and spatial fusion;
- anatomical graph reasoning over 12 computational lung regions;
- progressive reasoning and multi-task evidential prediction; and
- evaluation, calibration, uncertainty, explainability, and reporting utilities.

This is research software, not a medical device. It has not been validated for clinical use and must not be used to
diagnose, screen, triage, or make treatment decisions for patients.

## What is included

| Area | Included material |
|---|---|
| Implementation | `src/mars_tb/` and the runnable scripts in `scripts/` |
| Configuration | Model, data, evaluation, and training YAML files in `configs/` |
| Tests | Unit and synthetic end-to-end tests in `tests/` |
| Documentation | Installation, architecture, preprocessing, training, evaluation, and limitations in `docs/` |
| Reporting | CLAIM 2024, TRIPOD+AI, consistency audits, and artifact inventory in `reporting/` |
| Submission files | Manuscript, supplementary tables, and cover letter in `submission-materials/` |

The supplied archive contains no trained weights, private datasets, historical split assignments, or model-generated
prediction files. The public data sources remain subject to their own access terms. Reported manuscript metrics are
manuscript-reported values unless reproduced by a run from this repository.

## Offline-first quick start

After the Python dependencies have been installed, the repository can be tested without downloading a dataset,
checkpoint, or remote model:

```bash
pip install -e ".[dev]"
python -m pytest -m "not slow"
```

To exercise the training and evaluation path with generated data:

```bash
python scripts/make_synthetic_fixture.py --out-dir /tmp/mars-tb-synthetic
```

For real-data workflows, supply locally obtained images and manifests, then follow the guides in `docs/`.

## Attribution

The supplied manuscript lists the following authors:

1. Md Sanjid Khan
2. MD Mizanur Rahman
3. G. Durga Bhavani
4. Mazharul Islam
5. Ariful Mojumder (corresponding author)

See [`AUTHORS.md`](AUTHORS.md) and [`CITATION.cff`](CITATION.cff) for the repository attribution and citation record.

## Submission materials

The supplied manuscript, supplementary tables, and cover letter are preserved in [`submission-materials/`](submission-materials/)
for the planned submission workflow. The documents are included as provided; the repository README intentionally does
not identify a destination publication.

## License and reuse

No software license has been selected yet. Until the rights holders add a license, the repository remains all rights
reserved; see [`docs/licensing_status.md`](docs/licensing_status.md). Dataset terms are separate from software terms.

## Citation

Use [`CITATION.cff`](CITATION.cff) when citing this repository. The manuscript and supplementary tables are available
under `submission-materials/`.
