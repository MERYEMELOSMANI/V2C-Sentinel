# V2C-Sentinel

V2C-Sentinel is a replay-based research prototype for studying two alert levels in CAN masquerade detection:

- **Level 1:** an immediate local warning from logistic regression.
- **Level 2:** a random-forest confirmation, admitted through a token-bucket request budget and delayed by a recorded 5G trace.

The research question is: **How do immediate local warnings and budget-limited cloud confirmations differ in timeliness, false-alert burden, and communication demand?**

## Revised manuscript and results

*V2C-Sentinel: Evaluating Selective Confirmation for CAN Intrusion Detection* is an unpublished manuscript by **Meryem EL OSMANI** and **Nissrine BESTOUT**, supervised by **Prof. Asmaa BERDIGH** and **Prof. Khalid EL YASSINI**. The revised manuscript is private.

The retrospective replay pooled four development episodes, four evaluation episodes already familiar to the researchers, and one challenge episode from an excluded family. Clean-traffic counts come from a separate 1.610769 hours of recordings. Both classifiers ran locally. Recorded communication delays were applied during replay.

| Output | Attack episodes detected (of 9) | False-positive frames on clean traffic |
|---|---:|---:|
| Logistic-regression warning | 5 | 109,745 |
| Random forest alone | 5 | 188 |
| Confirmation requiring both classifiers | 3 | 1 |

Requiring agreement reduced false confirmations and missed episodes that either classifier could detect on its own. Local warnings continued throughout. In the four evaluation episodes, unrestricted remote confirmation met the 150 ms deadline in two cases at the primary trace alignment and one after a half-trace shift. A local cascade reproduced the filtering, so these results establish no advantage specific to cloud placement.

The [replay summary](results/confirmation_extension_20261015/summary.csv) contains the aggregate counts. For the table, sum `detected` over `development`, `evaluation`, and `challenge` for each local scenario. Read `false_raw` from its separate `clean` row. The timing comparison uses `timely_150` for `evaluation` / `remote_all`. Each trace alignment replays the same episodes.

## Earlier prototype workflow

Run commands from the repository root:

```powershell
python run_pipeline.py
python run_two_level_experiment.py
python validate_project.py
python generate_two_level_figures.py
```

The first command trains the original models and creates `results/tables/all_predictions.csv`. The second command produces the earlier two-level experiment in `results/final_two_level/`, with one attack episode and one normal recording in each of the development and test splits. The validator and figure generator use that experiment's artifacts. The retrospective replay above used separately fitted models and has a separate evidence archive.

## Earlier prototype files

| Purpose | File or directory |
|---|---|
| Recording-level train/dev/test split | `data/metadata/split_plan.csv` |
| Model training and predictions | `run_pipeline.py` |
| Original two-level experiment | `run_two_level_experiment.py` |
| Result validation | `validate_project.py` |
| Paper figures | `generate_two_level_figures.py` |
| Saved models | `models/` |
| Original two-level results | `results/final_two_level/` |
| Evaluation definition | `paper/evaluation_protocol.md` |
| Earlier IEEE-style draft | [17-page Word draft](paper/V2C_Sentinel_IEEE_17_Page_Journal_Draft.docx) |

## Data and features

ROAD signal-extraction recordings provide CAN identifiers, decoded signals, timestamps, and labels. Model inputs contain `ID` and columns beginning with `Signal_`; missing signal values are filled with `-1`. `Label` and `Time` are excluded from the features. The standardizer and both classifiers are fitted on the training recordings only. The local threshold is the 95th percentile of scores from the normal development recording.

The CICV5G urban-road n78 trace supplies recorded communication delays. It is applied by simulation time and is not synchronized with the ROAD recordings.

## Result directories

- `results/confirmation_extension_20261015/summary.csv` contains aggregate results from the revised manuscript's retrospective replay. The full later evidence archive remains separate.
- `results/final_two_level/` contains the earlier prototype's two-level results.
- `results/final/` is reserved for a clean rerun of the supplementary unified-policy experiment.
- `results/cloud_confirmation/` is reserved for the supplementary cloud-confirmation experiment.
- `legacy/` and `results/legacy_mixed_outputs/` contain historical material and must not be cited as current evidence.

## Validation

`test_correctness.py` exercises the earlier unified simulator's deadline, fallback, episode, grouping, and budget logic. `validate_project.py` checks the canonical two-level artifacts. The two checks serve different purposes and should both pass before a release.

## Installation

The minimal Conda environment is defined in `environment.yml`:

```powershell
conda env create -f environment.yml
conda activate v2c-sentinel
```

Raw datasets and large generated predictions are intentionally excluded from Git. A reproducible release must provide dataset acquisition instructions, exact package versions, and file hashes.
