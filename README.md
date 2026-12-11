# Cold-start detection of fuel-economy drops

Code and paper draft: *Cold-Start Detection of Fuel-Economy Drops: What an ML Expectation Adds to a Car's Own Early Trips* (Aditya Kumar).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/adityavkumar08-star/fuel-economy-drop-detection/blob/main/notebooks/fuel_drop_v12.ipynb)

## What this is
A newly monitored car has no mileage history. We predict an expected km/L from EPA ratings (ML model trained on 47,617 gasoline cars) and combine it with the car's own early trips in CUSUM-type detectors (hybrid calibration and a sequential hybrid).

## Main findings (see the paper for numbers and intervals)
- The ML expectation alone detects only 12-33% of faulty cars at a 5% false-alarm budget.
- Combining a prior with the car's own trips raises recall by 0.10-0.13 over own-trips-only at 10 trips (real trip histories of 102 cars, bootstrap intervals over cars).
- The sequential hybrid beats a prior-free self-starting CUSUM in all ten real-data settings tested.
- **A control experiment shows the ML model itself adds little once own trips exist:** a fleet-average prior costs the sequential hybrid only 0.005-0.025 recall on real cars.
- Known limits: it loses to the frozen hybrid when faults start in the first 30 trips; small faults on single trips are mostly missed; 5.8-7.5% of healthy 60-trip real histories still raise an alarm after retuning.

## Important limitation
**All faults are injected** (into simulated or real histories). No public dataset with real labeled fuel-economy faults was found. See `docs/real_fault_cases_outreach.md` and `data/real_cases_TEMPLATE.csv` for how to evaluate on real cases.

## How to run
1. Click the Colab badge (or upload `notebooks/fuel_drop_v12.ipynb` to Colab).
2. Runtime -> Run all (roughly 10-35 minutes depending on the machine). The notebook downloads the EPA file itself; the real-trip table from VED is embedded.
3. Tables are saved as CSV and figures as PNG in the Colab file panel. Seeds are fixed.
4. Optional: upload `real_cases.csv` (format in `data/real_cases_TEMPLATE.csv`) and re-run Cell 9 to evaluate real fault records. Thresholds come from simulation only.

## Layout
- `notebooks/` v12 (current) and v11 notebooks. Cell 9 is new in v12.
- `paper/` LaTeX source, figures and PDF.
- `Results/` result tables (CSV) and figures from the Colab run (exp_x_final12_real.csv and exp_z_retuned_real_order.csv hold the v12 results).
- `data/` template for real fault cases.
- `docs/` outreach kit for obtaining real fault data.

## Citation
See `CITATION.cff`. Data credits in `NOTICE.md`. License: MIT (code).
