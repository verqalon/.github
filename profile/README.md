# Verqalon

**Institutional Pre-Synthesis & Pre-Hardware Computational Falsification** · **[verqalon.com](https://verqalon.com)**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25309148.svg)](https://doi.org/10.5281/zenodo.25309148)
[![Hugging Face Dataset](https://img.shields.io/badge/🤗%20Dataset-gc5--falsification--benchmarks-FFD21E)](https://huggingface.co/datasets/Verqalon/gc5-falsification-benchmarks)
[![Platform](https://img.shields.io/badge/Live%20Studio-verqalon.com-18D2A6)](https://verqalon.com/studio)

Verqalon eliminates **90–98%** of dead-end therapeutic molecules (`cns_lead`, `small_molecule`, `protac_degrader`) and precision engineering designs (`5-axis CNC`, `Wire-EDM`, cryogenic optics) before wet-lab CRO synthesis or billet fabrication via the deterministic 5-stage **Gate Cascade™ (`GC-5` Molecular & `GC-5H` Pre-Hardware)**.

---

### Permanent Scientific Proof & Open-Source Repositories

| Resource / Repository | Specification |
| :--- | :--- |
| **[Permanent Zenodo DOI Whitepaper (`GC-5 v1.1.0`)](https://doi.org/10.5281/zenodo.25309148)** | Peer-grade 6-page molecular mathematical specification (`10.5281/zenodo.25309148`, Concept DOI `10.5281/zenodo.25309147`), 300-DPI `Radau` PK/PD & Monte Carlo charts, 15-DOI calibration matrix (`482/512 = 94.14%`), and 12 deterministic control molecules (`CC-BY-4.0`). |
| **[Pre-Hardware Technical Whitepaper (`GC-5H v1.0` PDF)](https://verqalon.com/brand/Verqalon_GC5H_PreHardware_Whitepaper_v1.0.pdf)** | Typeset 4-page `GC-5H` thermo-mechanical specification covering Gates `H1–H5`, 6-alloy Mass vs. CTE Drift Pareto sweeps, 5 engineering-standards benchmarks (`HM-01`–`HM-05`, `179/190 = 94.21%`), and `SD-CNC/1.0` deliverables. |
| **[Hugging Face Parquet Dataset](https://huggingface.co/datasets/Verqalon/gc5-falsification-benchmarks)** | Interactive open dataset (`doi_benchmarks` & `control_molecules` splits) with standalone RDKit + SciPy `Radau` reproduction script (`reproduce_gc5_controls.py`). |
| **[`verqalon-python` (`v1.5.0`)](https://github.com/verqalon/verqalon-python)** | Zero-dependency Python 3.10+ SDK & CLI covering `GC-5`, `POST /api/v1/falsify/batch` (25 SMILES), `POST /api/v1/falsify/compare` (A/B regioisomer diff), `GC-5H` pre-hardware + **6-alloy Pareto trade studies (`verqalon trade-study`)** + **8-grade tolerance sensitivity**, Blind Vault permalinks & Atom feed (`verqalon vault-asset`), `SD-ECHO`/`SD-CNC` downloads, OpenAPI 3.1, and offline **`KL-SHA256`** verification. |
| **[`gc5-falsification-benchmarks` (`v1.2.1`)](https://github.com/verqalon/gc5-falsification-benchmarks)** | Full reproducible benchmark repository across **702 calibrated controls (`661` killed = `94.16%`)**: 15 molecular DOI cohorts (`BM-01`–`BM-15`, `512` controls) + 5 Pre-Hardware engineering standards cohorts (`HM-01`–`HM-05`, `190` designs), both typeset PDF whitepapers, standalone RDKit & SciPy `Radau` reproduction scripts, and 11 verified SHA-256 checksums. |
| **[`verqalon.github.io`](https://verqalon.github.io/)** | Public developer & open-science documentation hub. |

---

### Live Production Platform (`verqalon.com`)

| Module | Capabilities |
| :--- | :--- |
| **[Gate Cascade™ Studio (`GC-5` & `GC-5H`)](https://verqalon.com/studio)** | Live dual-domain workbench: **Molecular `GC-5`** (RDKit PAINS/CNS-MPO, `ETKDGv3`/`MMFF94s` 3D strain, Kuntz `LE ≤ 0.50`, stiff `Radau` PK/PD & PROTAC hook-effect ODEs, 500-draw MC → `SD-ECHO` 384-well `2.5 nL` Echo CSV + AF3 JSON + Boltz-2 YAML) and **Pre-Hardware `GC-5H`** (5-axis CNC/EDM DFM, cryogenic CTE drift, Von Mises/buckling/Goodman fatigue, 50 ms `Radau` shock ODE, 500-draw CNC tolerance MC → `SD-CNC` CMM CSV + CalculiX `.inp` + STEP AP242). |
| **[Pre-CRO & Pre-CNC Falsification Audits](https://verqalon.com/audits)** | Fixed-scope institutional engagements (`$5,000`–`$25,000`) under mutual CDA with encrypted intake and direct SOW settlement. |
| **[Blind Vault™ (`BV-NDA`) Data Room](https://verqalon.com/vault)** | Zero-disclosure out-licensing pipeline (**8 pre-cleared assets**: 5 Biopharma + 3 Cryogenic/Optical Pre-Hardware) attested via immutable SHA-256 commitments with zero public SMILES, InChIKey, or STEP leakage. |
| **[Benchmarks, OpenAPI 3.1 & Web Crypto Verifier](https://verqalon.com/benchmarks)** | 20 empirical molecular + hardware calibration cohorts (`702` controls), [OpenAPI 3.1 JSON](https://verqalon.com/api/v1/openapi-spec), [Status Telemetry](https://verqalon.com/api/v1/status/metrics), and 100% client-side Web Crypto **`KL-SHA256`** tamper verifier. |
| **Governance & Compliance** | Operated from The Netherlands (EU) · [Terms of Service](https://verqalon.com/terms) · [Privacy & GDPR](https://verqalon.com/privacy) · [Security Architecture](https://verqalon.com/security) · [Compliance Dossier](https://verqalon.com/compliance) · [`llms.txt`](https://verqalon.com/llms.txt) |
| **Official Channels** | [YouTube `@verqalon`](https://www.youtube.com/@verqalon) · [Hugging Face `verqalon`](https://huggingface.co/verqalon) · [X `@verqalon`](https://x.com/verqalon) |
