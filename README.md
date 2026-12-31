# Cranivio — RUO/EDU Documentation & Synthetic Export Schema

**Cranivio** ([https://cranivio.ai/en/](https://cranivio.ai/en/)) is a web-based **research and educational (RUO/EDU)** platform for structured 2D cephalometry and 3D CBCT craniofacial morphometry workflows.

> **Regulatory Notice (RUO/EDU):** Cranivio is intended strictly for scientific research, methodological review, and education. It does **not** carry a CE mark for medical use (EU MDR 2017/745 / UK MDR 2002) and is **not** FDA-cleared. Do not use outputs for clinical diagnosis, treatment planning, or patient care decisions.
>
> **Patent & IP Notice:** This repository contains **public documentation, classical literature references, and 100% fictional synthetic export schema examples only**. No source code, proprietary software components, models, weights, or internal technical details are published here. Certain underlying methods are subject to pending patent protection.

## Classical Morphometric Scope (Educational Reference)

- **2D lateral cephalometry:** Steiner, Tweed, Wits, McNamara, Björk–Jarabak, and Ricketts analyses.
- **2D scale verification:** Conceptual workflow covering DICOM spatial metadata (`PixelSpacing`) and manual reference-segment review.
- **Cervical vertebral maturation (CVM 2D / 3D):** Classical C2–C4 morphological staging (Baccetti et al., 2005) with explicit incomplete-C4 coverage documentation.
- **Midpalatal suture maturation (MPS 3D):** Five-stage axial CBCT morphological classification (Angelieri et al., 2013).
- **CBCT synthetic lateral cephalogram (DRR):** Lateral projection concept for volumetric research datasets.
- **3D airway morphometry:** Segment volume (cm³) and minimum cross-sectional area (MCA, mm²) with explicit anatomical boundary reporting.
- **3D craniofacial asymmetry & dental arch indices:** Bilateral comparison relative to the midsagittal plane (MSP; Habets et al., 1988), Little's Irregularity Index (1975), ALD 3–3, and Anterior Bolton ratio (1958).

## Key Links

- **Platform (EN):** [https://cranivio.ai/en/](https://cranivio.ai/en/)
- **Methodological Reference Guides (7 languages):** [https://cranivio.ai/en/metodologia/](https://cranivio.ai/en/metodologia/)
- **Sample Synthetic Report:** [https://cranivio.ai/en/raport/](https://cranivio.ai/en/raport/)
- **Research Access Application (RUO/EDU):** [https://cranivio.ai/en/cennik/](https://cranivio.ai/en/cennik/)
- **Privacy & Data Handling:** [https://cranivio.ai/en/prywatnosc/](https://cranivio.ai/en/prywatnosc/)
- **Zenodo Record (DOI v1.0.0):** [https://doi.org/10.5281/zenodo.25833355](https://doi.org/10.5281/zenodo.25833355) ([https://zenodo.org/records/25833355](https://zenodo.org/records/25833355))
- **Concept DOI (all versions):** [https://doi.org/10.5281/zenodo.25833354](https://doi.org/10.5281/zenodo.25833354)
- **Contact:** `research@cranivio.ai` | `contact@cranivio.ai`

## Synthetic Export Examples

See [examples/synthetic-report-schema-example.json](examples/synthetic-report-schema-example.json) and [examples/synthetic-report-schema-example.csv](examples/synthetic-report-schema-example.csv) for **100% fictional placeholder examples** (`SYNTHETIC_DEMO_ONLY`) illustrating structured tabular exports for R, SPSS, or Python workflows.

## How to Cite

See [CITATION.cff](CITATION.cff) for machine-readable citation metadata.

- Kazimierczak W. (ORCID: [0000-0002-8372-0550](https://orcid.org/0000-0002-8372-0550)), Kazimierczak N. (ORCID: [0000-0002-1850-3525](https://orcid.org/0000-0002-1850-3525)). *Cranivio — Research and Educational Documentation for 2D & 3D CBCT Craniofacial Morphometry (RUO/EDU)*. Version 1.0.0. 2026. [https://cranivio.ai/en/](https://cranivio.ai/en/) · DOI: [10.5281/zenodo.25833355](https://doi.org/10.5281/zenodo.25833355).

## License

The documentation text and synthetic schema examples in this package are distributed under the terms in [LICENSE](LICENSE). The Cranivio platform, software, models, and underlying methods remain strictly proprietary and are **not** licensed under MIT.
