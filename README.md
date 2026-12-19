# CITE

**CITE: Evidence-Grounded Tactic Inference and the Measurement Impact of Gold-Label Conventions**

The 19 December revision adds a paired comparison of any-turn and final-turn success on the same trajectories, with the decoder held fixed. The CASIE-14 no-retrieval reference is +P (0.53 final SR). The plain planner (0.52) is a separate control.

This snapshot accompanies the December 2026 revision of CITE for IEEE Transactions on Information Forensics and Security. It contains selected runs for the mechanism and evaluation controls, with replay code and aggregate tables. There is no need to install a model to check these results.

## Verify the results

Extract CITE_v31_release_delta_20261219.zip and open the CITE_v31_release_delta directory. Run the following with Python 3.8 or later from that directory.

    python -I analysis/recount.py checks

The program runs 182 checks. It uses only the Python standard library. These checks cover selected results, not a full reproduction of training, commercial-model evaluations or human annotation. The check for GRPO uses the reported discordant counts. The paired stopping analysis uses report-level predictions from the four matched runs.

## Files in the release

The main archive contains predictions for 62 runs (11 Table II rows and 51 control runs), code variants, evaluation launchers and configuration files. See predictions/RUNS.csv for run identifiers, analysis/recount.py for metric definitions, MANIFEST_delta.csv for checksums, and the enclosed README.md for full instructions and the mapping to manuscript sections. The archive does not include the complete historical project tree.

CITE_v31_ctia_corpusA_20261217.zip contains the separate CTIA-14 corpus used in the archived +R run. It is unnecessary for checking the released predictions. Use it only for rerunning retrieval under the applicable source-data terms. The other datasets and pretrained and fine-tuned model weights must be obtained separately for new runs.

## Data notice

The dataset links below identify upstream sources. Follow the applicable access, usage, attribution and redistribution terms for each resource. The code license does not grant rights to third-party report text. The release excludes raw test reports, explicit test gold-label files and individual human-rating workbooks. The per-step overlap counts support score recomputation.

## Download source datasets

Use the original sources for the full datasets. The separate corpus archive is described above.

| Resource | Official access | Notes for CITE |
| --- | --- | --- |
| CASIE | https://github.com/Ebiquity/CASIE | Use the source corpus and annotations, then run the supplied CASIE conversion and rule-label pipeline. CASIE-14 is a derived formulation, not an upstream release. |
| CTI-HAL | https://github.com/dessertlab/CTI-HAL | Use the upstream analyst annotations and preserve APT-group separation. |
| CTINexus | https://github.com/peng-gao-lab/CTINexus | Obtain the upstream reports and annotations separately. CTINexus-14 is a derived formulation. |
| MITRE ATT&CK STIX data | https://github.com/mitre-attack/attack-stix-data | Use the Enterprise collection and pin the version used for a reproduction run. |
| PPDPP upstream code | https://github.com/dengyang17/PPDPP | CITE extends the PPDPP planner structure. Check the upstream license and notices before redistribution. |
| CTIA source article | https://www.mdpi.com/2079-9292/14/2/324 | A separate official public dataset-download URL was not verified during packaging. Obtain CTIA from the AT4CTIRE or CITE authors, subject to the applicable terms. CTIA-14 is a derived formulation. |
