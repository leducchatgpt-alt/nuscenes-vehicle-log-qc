# nuScenes Vehicle Log Quality Check & Driving KPI Report

Validate vehicle CAN bus logs from a public autonomous-driving dataset and compute driving KPIs per scene, the way test-drive data is checked before analysis.

**Key results (20 scenes, 2.6 km, 6.5 min of driving)**
- Sampling rates match nominal values (2 Hz and ~50 Hz); no missing values.
- 2 scenes flagged for review: one short pose dropout, and one scene where the two speed sources disagree.
- The disagreement turned out to be a **sign-convention issue during a reversing manoeuvre**, which also produced the only "hard braking" event in the sample. After review, the sample contains **no real hard braking**.

## Data
- **Source:** [nuScenes](https://www.nuscenes.org/) CAN bus expansion (Motional), license CC BY-NC-SA 4.0.
- **Messages used:** `vehicle_monitor` (~2 Hz: vehicle speed, steering angle) and `pose` (~50 Hz: velocity and acceleration in the ego frame).
- **Sample:** 20 randomly selected scenes (fixed seed 42 for reproducibility), about 20 s each.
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
| Check | Result |
|---|---|
| Sampling rate | `vehicle_monitor` 2.0 Hz in all scenes; `pose` 49.9–50.0 Hz (nominal 50 Hz) |
| Missing values | 0% in speed, steering, velocity and acceleration |
| Gaps | 1 gap in `pose`, scene-0796 (0.06 s, about two missed samples) |
| Abnormal values | 1 steering-rate jump in `vehicle_monitor`, scene-0945 |
| Speed cross-check | Median per-scene difference 0.016 m/s (0.06 km/h); 19 of 20 scenes never exceed 0.5 m/s |

**Example: scene-0945, two speed sources disagree.**
Between about 8 s and 10 s, `pose` velocity goes negative (down to about -3 km/h) while `vehicle_monitor` shows +3 km/h. The magnitudes match but the signs are opposite, so 7% of matched points exceed the 0.5 m/s tolerance (max 1.6 m/s). The car stops, moves backwards briefly, then drives forward, which looks like a reversing manoeuvre: `pose` velocity is signed in the ego frame, while `vehicle_monitor` speed is reported as a magnitude. The same scene has the steering-rate flag and the only hard braking event (-4.1 m/s²), which comes from the abrupt step in `pose` velocity at the start of the reverse motion, not from real braking.

**Takeaway:** a threshold-based KPI can be triggered by a data convention rather than by driver behaviour, so KPIs are reported together with a data-quality status and flagged scenes are reviewed before conclusions are drawn.

![Speed cross-check](outputs/02_speed_crosscheck.png)
![Data quality](outputs/01_data_quality.png)

## KPI results
| KPI (20 scenes) | Value |
|---|---|
| Distance analysed | 2.61 km |
| Median average speed per scene | 22.9 km/h |
| Highest speed | 60.2 km/h (scene-1078, average 57 km/h) |
| Hard braking events | 1 detected → 0 after review (see scene-0945) |

- Driving in the sample is calm: the smoothed longitudinal deceleration stays above -2 m/s² in every scene except the reversing case.
- Four low-speed scenes (0878, 0945, 0557, 0494) spend 17–82% of the time stopped, consistent with stop-and-go urban traffic; scene-0878 is almost stationary (82% stopped, average 1.5 km/h).
- Average speed ranges from 1.5 to 57 km/h, so per-scene KPIs should be compared within similar driving conditions.

![Acceleration distribution](outputs/03_accel_distribution.png)
![Hard braking](outputs/04_kpi_hard_braking.png)

## Limitations
- Sample of 20 short scenes (about 6.5 minutes in total), not the full dataset.
- Thresholds are fixed assumptions, not tuned per vehicle.
- Pose velocity is not an independent ground truth.
- The reversing interpretation of scene-0945 should be confirmed with the gear signal.

## Next steps
- Detect reverse segments (gear signal or negative pose velocity) and compare absolute speeds, so reversing is not counted as a mismatch or as hard braking.
- Power BI dashboard (Data Quality page + Driving KPI page).
- Load summary tables into SQL; compare Boston vs. Singapore and day vs. night using scene metadata.
- Run on all scenes; add steering-based KPIs (sharp turns) and a wheel-speed cross-check.

## Repository
```
nuscenes_can_bus_quality_kpi.ipynb   analysis notebook (Colab)
outputs/data_quality_report.csv      quality checks per scene and message
outputs/speed_crosscheck.csv         speed comparison per scene
outputs/kpi_per_scene.csv            driving KPIs per scene
outputs/*.png                        charts
```

## How to run
1. Get `can_bus.zip` (CAN bus expansion) from nuscenes.org and put it on Google Drive, or download it directly in Colab with `wget`.
2. Open `nuscenes_can_bus_quality_kpi.ipynb` in Google Colab and run all cells.
3. Results are written to `outputs/`.

## Tools
Python, Pandas, NumPy, Matplotlib, Google Colab.
