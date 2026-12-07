
# CITE

**CITE: Evidence-Grounded Tactic Inference and the Measurement Role of Gold-Label Conventions**

This lite repository accompanies the v23 manuscript submitted to *IEEE Transactions on Information Forensics and Security*. It contains the research code, configurations, aggregated results, selected model outputs, and key experiment logs. Large source datasets, derived dialogue corpora, model checkpoints, human-evaluation workbooks, and bulk training logs are intentionally excluded.

CITE studies document-level multi-label inference of 14 MITRE ATT&CK tactics from cyber threat intelligence (CTI) reports. The framework combines a deterministic multi-turn runtime, evidence retrieval, a RoBERTa-large dialogue planner, and calibrated decoding. The experiments also examine whether model rankings remain stable when the gold-label convention changes.

## Important scope

This is a research snapshot, not a one-click production package. Historical scripts retain server-specific paths and require local model weights. Exact numerical reproduction requires the same source-data versions, preprocessing, checkpoints, and decoding configuration. The v23 manuscript is the authoritative source for the reported claims. Historical result files may describe earlier configurations and should be interpreted through their run identifiers.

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

## What is excluded

- Raw CASIE, CTIA, CTINexus, and CTI-HAL source documents and annotations.
- Derived CASIE-14, CTIA-14, CTINexus-14, CTI-HAL, and human50 dialogue text.
- Base models, supervised checkpoints, and reinforcement-learning checkpoints.
- Original books, retrieval-corpus text, recovery archives, and third-party Git history.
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

A public download page does not by itself grant permission to redistribute derived text. See `DATA_AND_THIRD_PARTY_NOTICES.md` before making this repository public.

## Local setup

The historical environment used Python 3.12.3, PyTorch 2.3.1 with CUDA 12.1, Transformers 4.37.2, and FSChat 0.2.36 on an RTX 4090. Other operating systems and CUDA versions have not been verified.

```bash
git clone &lt;your-repository-url&gt; CITE
cd CITE
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r environment/requirements-core.txt

