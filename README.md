# nuScenes Vehicle Log Quality Check & Driving KPI Report

Validate vehicle CAN bus logs from a public autonomous-driving dataset and compute driving KPIs per scene, the way test-drive data is checked before analysis.

> Status: analysis notebook complete; results section is updated after each run on the real data.

## Data
- **Source:** [nuScenes](https://www.nuscenes.org/) CAN bus expansion (Motional), license CC BY-NC-SA 4.0.
- **Messages used:** `vehicle_monitor` (~2 Hz: vehicle speed, steering angle) and `pose` (~50 Hz: velocity and acceleration in the ego frame).
- **Sample:** 20 randomly selected scenes (fixed seed 42 for reproducibility).
- Raw data is **not** included in this repository. Download `can_bus.zip` from nuscenes.org.

## Method
| Step | What | Pandas / tools |
|---|---|---|
| 1. Collect & consolidate | Load per-scene JSON logs, merge into one table per message | `json`, `pd.concat` |
| 2. Clean & standardize | Convert microsecond timestamps, sort, remove duplicates, unify units (km/h and m/s) | `to_datetime`, `drop_duplicates` |
| 3. Data quality check | Actual vs. nominal sampling rate, gaps (> 3x nominal interval), missing values, physically implausible values (speed, acceleration, steering rate); compare with the official nuScenes CAN blacklist | `diff`, `groupby` |
| 4. Cross-check | Vehicle speed vs. pose velocity, matched by nearest timestamp (50 ms tolerance) | `merge_asof` |
| 5. KPI analysis | Distance, average/max speed, stop time, hard braking events (< -3 m/s², 0.1 s smoothing) per scene, tagged with data-quality status | `rolling`, `groupby` |
| 6. Reporting | CSV summary tables and charts | Matplotlib |

All thresholds are defined in one configuration cell of the notebook.

## Data quality findings
_To be filled after running on the real data: number of scenes flagged, examples of gaps / abnormal values, how they were found._

## KPI results
_To be filled: key numbers and 2-3 sentences of insight._

## Limitations
- Sample of 20 scenes, not the full dataset.
- Thresholds are fixed assumptions, not tuned per vehicle.
- Pose velocity is not an independent ground truth.

## Next steps
- Power BI dashboard (Data Quality page + Driving KPI page).
- Load summary tables into SQL; compare Boston vs. Singapore and day vs. night using scene metadata.
- Steering-based KPIs (sharp turns) and wheel-speed cross-check.

## How to run
1. Upload `can_bus.zip` to Google Drive at `MyDrive/nuscenes/can_bus.zip`.
2. Open `nuscenes_can_bus_quality_kpi.ipynb` in Google Colab and run all cells.
3. Results are written to `outputs/` (CSV tables, PNG charts, README draft).

## Tools
Python, Pandas, NumPy, Matplotlib, Google Colab.
