# Wormhole – Evaluation Scorecard (`score.py`)

A small Python module that **grades an anomaly detector**. It does not detect
anomalies itself. It takes the detector's alerts, compares them with a list of
VM instances that *really* failed, and prints how good the detector was.

> **Analogy:** a smoke-alarm system. The detector rings alarms, the label file is
> the fire department's report of real fires, and `score.py` is the report card
> comparing the two.

---

## Contents

| File | Purpose |
|---|---|
| `score.py` | The scorecard: loads labels, computes metrics, prints results |
| `__init__.py` | Empty file that makes the folder a Python package (`eval`) |
| `__pycache__/` | Auto-generated compiled caches (safe to ignore or delete) |
| `README.md` | This document |

## Requirements

- Python 3.10+ (the code uses `set[str]` and `X | None` type hints)
- `pandas` and `pyarrow` (to read `.parquet` files)

```bash
pip install pandas pyarrow
```

## Inputs

| Input | Default path | What it is |
|---|---|---|
| Anomalies | `data/processed/anomalies.parquet` | The detector's alerts. Columns used: `scope` (`instance` or `window`), `source` (`abnormal` or `normal2`), `instance_id` |
| Labels | `data/raw/anomaly_labels.txt` | The answer key: IDs (UUIDs) of VM instances that really failed. Other text in the file is ignored |
| Instances (optional) | `instances.parquet` beside the anomalies file | Which instances appear in each data source. Enables the extra checks |

## Usage

Run from the project root (the folder that contains the `eval/` package):

```bash
python -m eval.score \
  --anomalies data/processed/anomalies.parquet \
  --labels data/raw/anomaly_labels.txt
```

Optional: `--instances path/to/instances.parquet`

> The zip has `score.py` at its top level. To run it as `eval.score`, place
> these files in a folder named `eval/`.

## How it works

1. **Load the answer key.** A regex pulls every UUID out of the labels file. The result is a set called `failed`.
2. **Filter the alerts.** Keep only instance-level alerts (`scope == "instance"`) from the `abnormal` source. These form the set `flagged`.
3. **Count correct catches.** `true_positives = len(flagged & failed)`, the VMs that are in both sets.
4. **Compute the metrics** (below) and print them.

## Metrics explained

```
precision = true_positives / len(flagged)
recall    = true_positives / len(failed)
```

| Metric | Plain meaning |
|---|---|
| `precision` | Of the VMs I flagged, how many really failed? Low means many false alarms |
| `recall` | Of the VMs that really failed, how many did I catch? Low means many misses |
| `flagged_abnormal` | Number of distinct VMs flagged |
| `failed_instances` | Number of VMs in the answer key |
| `true_positives` | Flagged VMs that really failed |
| `missed` | IDs of failed VMs the detector did not flag |
| `false_alarms_normal2` | Total alerts raised on `normal2`, a dataset that should be healthy |
| `normal2_instance_alerts` | Distinct `normal2` VMs that triggered an instance alert |
| `normal2_window_alerts` | Window-level alerts raised on `normal2` |

If the instances file is available, two more are reported:

| Metric | Plain meaning |
|---|---|
| `normal2_instances` | Total distinct VMs in `normal2` |
| `normal2_instance_alert_rate` | Fraction of healthy VMs that were wrongly alerted on |
| `labeled_instances_without_session` | Failed VMs that never appear in the logs, so they were impossible to catch |

Division by zero is guarded: if nothing was flagged, precision is reported as `0.0`.

### Worked example

- Really failed: `{A, B, C, D}`
- Detector flagged: `{A, B, E}`
- True positives: `{A, B}`, so 2
- Precision = 2 / 3 = **0.67** (E was a false alarm)
- Recall = 2 / 4 = **0.50** (C and D were missed)

### Why both?

Flagging everything gives perfect recall but terrible precision. Flagging only
sure cases gives high precision but poor recall. The scorecard reports both,
plus the `normal2` false-alarm counts.

## Notes and limitations

- Only **instance-level** alerts from the `abnormal` source are matched against the labels. Window-level alerts are counted only as `normal2` false alarms.
- The detector and the data are not part of this package; this module only evaluates.
- Source and scope names (`abnormal`, `normal2`, `instance`, `window`) must match the detector's output exactly.
