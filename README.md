# CITE

**CITE: Evidence-Grounded Tactic Inference and the Measurement Impact of Gold-Label Conventions**

This repository accompanies the revised CITE manuscript (version v31, December 2026) submitted to *IEEE Transactions on Information Forensics and Security*. It contains the research code, configurations, aggregated results, selected model outputs, and key experiment logs. Large source datasets, derived dialogue corpora, model checkpoints, human-evaluation workbooks, and bulk training logs are intentionally excluded.

CITE studies document-level multi-label inference of 14 MITRE ATT&CK tactics from cyber threat intelligence (CTI) reports. The framework combines a deterministic multi-turn runtime, evidence retrieval, a RoBERTa-large dialogue planner, and calibrated decoding. The experiments also examine whether model rankings remain stable when the gold-label convention changes.

The v31 release documents how the manuscript evaluates evidence mechanisms: best-turn credit under the benchmark's gold-gated stop, gold-free stopping, an executed random-passage control, a decode-matched fixed action schedule, and a single-pass control. `CITE_v31_release_delta_20261217.zip` holds the per-report predictions behind these controls and `analysis/recount.py`, which recomputes the numbers they support with the Python standard library.

## Important scope

This is a research snapshot, not a one-click production package. Historical scripts retain server-specific paths and require local model weights. Exact numerical reproduction requires the same source-data versions, preprocessing, checkpoints, and decoding configuration. The v31 manuscript is the authoritative source for the reported claims. For the control experiments of Sections IV-E, V-B, V-C and VI, the v31 release delta is the reference. Historical result files may describe earlier configurations and should be interpreted through their run identifiers.

## What is included

| Path | Contents |
| --- | --- |
| `project/PPDPP-main/PPDPP-main/` | Main planner, runtime, retrieval, decoding, training, and evaluation code |
| `scripts/` | Data conversion, training, calibration, evaluation, retrieval, and analysis entry points |
| `configs/` | Per-tactic thresholds and decoding configurations |
| `manifests/` | Label space, split descriptions, and campaign notes |
| `run_logs/` | Compact metric files, calibration summaries, and four representative full evaluation logs |
| `results/` | Main result summaries, ablations, seeds, backbones, and harvested metrics |
| `cross_regime/` | CTI-HAL processing code, seven-fold metrics, GPT comparisons, teacher-audit summaries, and selected outputs |
| `human_evaluation/` | Aggregate statistics and verification code, without rating workbooks or report excerpts |
| `environment/` | Historical environment freeze and core dependency list |
| `RESULTS_GUIDE.md` | Map from the manuscript's main claims to the retained evidence |
| `MANIFEST.csv` | File sizes and SHA-256 hashes for integrity checking |
| `CITE_v31_release_delta_20261217.zip` | v31 release delta: per-report predictions of 62 runs (the 11 Table II rows and 51 control runs), isolated code variants, launch scripts without machine-specific paths, aggregate result tables, and `analysis/recount.py`, which recomputes the 141 manuscript numbers these runs support; its `README.md` has the details |
| `CITE_v31_ctia_corpusA_20261217.zip` | CTIA-14 corpus file used by the archived Table II +R row (sha256 prefix `ce788ae4`); contains report text, see the data notice |

## What is excluded

- Raw CASIE, CTIA, CTINexus, and CTI-HAL source documents and annotations.
- Derived CASIE-14, CTIA-14, CTINexus-14, CTI-HAL, and human50 dialogue text.
- Base models, supervised checkpoints, and reinforcement-learning checkpoints.
- Original books, retrieval-corpus text (except the CTIA-14 corpus file of the archived +R row, released as `CITE_v31_ctia_corpusA_20261217.zip`), recovery archives, and third-party Git history.
- Gold labels of the test reports. The released prediction files give, per step, the overlap counts with the gold set, which the recomputation needs; the labels themselves are not included.
- Bulk training logs, per-example judge dumps, and human-evaluation workbooks.
- Credentials and private server configuration. Users must supply their own credentials for new commercial-model calls.

## Download source datasets

The dataset files themselves are not redistributed in this lite package. Obtain them from the upstream sources and follow the corresponding licenses and citation requirements.

| Resource | Official access | Notes for CITE |
| --- | --- | --- |
| CASIE | https://github.com/Ebiquity/CASIE | Use the source corpus and annotations, then run the supplied CASIE conversion and rule-label pipeline. CASIE-14 is a derived formulation, not an upstream release. |
| CTI-HAL | https://github.com/dessertlab/CTI-HAL | Use the upstream analyst annotations and preserve the APT-group splits produced by `prepare_ctihal_cv.py`. |
| CTINexus | https://github.com/peng-gao-lab/CTINexus | Use the upstream reports and annotations, then run `scripts/convert_ctinexus_to_dialog_14.py`. CTINexus-14 is a derived formulation. |
| MITRE ATT&CK STIX data | https://github.com/mitre-attack/attack-stix-data | Use the Enterprise collection and pin the version used for a reproduction run. |
| PPDPP upstream code | https://github.com/dengyang17/PPDPP | CITE extends the PPDPP planner structure. Check the upstream license and notices before redistribution. |
| CTIA source article | https://www.mdpi.com/2079-9292/14/2/324 | A separate official public dataset-download URL was not verified during packaging. Obtain CTIA from the AT4CTIRE or CITE authors, subject to the applicable terms. CTIA-14 is a derived formulation. |

## Verify the released numbers

Unpack `CITE_v31_release_delta_20261217.zip` and run the following from the unpacked folder. It needs Python 3.8 or newer and nothing else: no dataset, model weight or GPU.

```bash
python analysis/recount.py checks
```

The command recomputes the 141 manuscript numbers that the released per-report predictions support and prints PASS or FAIL for each. The README inside the package lists the other commands.

## Data notice

A public download page does not by itself grant permission to redistribute derived text. See `DATA_AND_THIRD_PARTY_NOTICES.md` before making this repository public.

## Local setup

The historical environment used Python 3.12.3, PyTorch 2.3.1 with CUDA 12.1, Transformers 4.37.2, and FSChat 0.2.36 on an RTX 4090. Other operating systems and CUDA versions have not been verified.

```bash
git clone <your-repository-url> CITE
cd CITE
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r environment/requirements-core.txt
```
