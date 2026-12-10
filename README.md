# HQ-TCAN early warning of severe energy shortages: source code

This folder has the code behind the paper's results, tables and figures. The `results/` and `results_v2/` folders already hold the outputs we used, so you can redo the tables and figures (step 6) without re-running the full pipeline.

1- **Download the dataset (OPSD).** The load, wind and solar profiles come from Open Power System Data, Time Series package, version 2020-10-06.
   - Page: https://data.open-power-system-data.org/time_series/2020-10-06/
   - File: `time_series_60min_singleindex.csv` (about 125 MB). Put it in `data/`.
   - If you keep it somewhere else, set `export OPSD_CSV=/path/to/time_series_60min_singleindex.csv`.
   - The code reads only the German columns (`utc_timestamp`, `DE_load_actual_entsoe_transparency`, `DE_solar_profile`, `DE_wind_profile`) for 2015 to 2019. The years 2015 to 2017 are used for training, 2018 for validation and 2019 for testing.

2- **Test system.** You don't need to download anything else. The high-renewable stress-test scenario of the German system is built in `data.py`: PV and wind capacities, battery energy and power limits, efficiencies and the firm dispatchable capacity (Table 1). The firm capacity `G` is calibrated on the training years so that energy is not served in about 20% of hours, which gives `G = 36,100 MW` and the severe-shortage threshold `zeta = 8,351.4 MWh` (90th percentile of training ENS).

3- **Set up Python** (we used Python 3.13):
   ```
   pip install -r requirements.txt
   export OMP_NUM_THREADS=1      # avoids slowdowns when several runs share the CPU
   ```
   We tested with numpy 2.5, pandas 3.0, scikit-learn 1.9, autograd 1.9, matplotlib 3.11 and PennyLane 0.45. No GPU and no quantum SDK are needed for training: the 4- and 6-qubit circuits are simulated exactly in `qsim.py` and differentiated with autograd. PennyLane is used only to check that simulator.

4- **Run the main pipeline.** Run these commands in order from this folder.
   ```
   python data.py                      # adequacy simulation, ENS and labels -> sim.pkl (a few seconds)
   python test_qsim.py                 # optional: simulator vs PennyLane (differences ~1e-16)
   python tune.py search hq            # HQ-TCAN settings search, validation year only
   python tune.py search lstm          # LSTM settings search, validation year only
   python final_all.py hqtcan2 lstm qsann hqtcn persistence
                                       # best setting per model, 3 seeds, test year 2019 (Table 2, Fig. 2)
   python final_analysis.py            # Table 2 summary and moving-block bootstrap of the differences
   ```
   The search stage never sees the test year. Model settings are chosen on the validation PR-AUC, and the alarm threshold on the validation G-Mean. All neural models share the same severity-weighted loss (`lambda = 1`), optimiser, learning-rate schedule and stopping rule.

5- **Run the extra studies.** These use the base configuration of HQ-TCAN (`lambda = 3`).
   ```
   python run.py main                  # base HQ-TCAN and persistence
   python run.py ablation              # w/o attention, w/o dilation, lambda = 0 (Table 3)
   python run.py reup                  # data re-uploading readout (Table 3)
   python run.py lam                   # severity weight lambda in {0, 1, 3, 5} (Fig. 3c)
   python run.py pct                   # severity percentile 85 to 99 (Fig. 3a)
   python run.py horizon               # lead time 1 to 24 h (Fig. 3b)
   ```
   `sh run_all.sh` runs steps 4 to 6 in one go.

6- **Make the tables and figures.**
   ```
   python make_tables.py               # -> tables/table2_comparison.tex, tables/table3_ablation.tex,
                                       #    tables/fig3ab_coordinates.tex, and the lambda selection
   python make_figures.py              # -> figures/fig_convergence.png (Fig. 2), figures/fig_lambda.png (Fig. 3c)
   ```
   Fig. 1 is drawn in TikZ, and Figs. 3a and 3b in pgfplots, inside the LaTeX source. Their data are in `tables/fig3ab_coordinates.tex`.

7- **What's in the code.**
   - `data.py`: OPSD profiles, PV model, battery dispatch, energy not served and the firm-capacity calibration
   - `qsim.py`: exact batched state-vector simulator (angle encoding, ZZ feature map, RealAmplitudes)
   - `models.py`: HQ-TCAN, its ablation variants, and the LSTM, HQTCN and QSANN comparison models
   - `train.py`: 24-hour input windows, severity-weighted loss, training loop, metrics and threshold calibration
   - `tune.py` and `final_all.py`: validation-only settings search and the final 3-seed test runs
   - `run.py`: base-configuration runs for the ablation and sensitivity studies
   - `final_analysis.py`: Table 2 summary and the moving-block bootstrap
   - `make_tables.py` and `make_figures.py`: tables and figures from the cached results
   - `test_qsim.py`: check of the simulator against PennyLane

8- **Notes.**
   - `results_v2/` holds the search and final runs behind Table 2 and Fig. 2, including the test scores (`.npz`) used by the bootstrap. `results/` holds the base-configuration runs behind Table 3 and Fig. 3. Every run is cached, so a script skips any run whose output already exists. Delete these folders to re-run from scratch.
   - `sim.pkl` is left out because `data.py` recreates it in a few seconds. It is needed by `final_analysis.py` and by any training run.
   - One HQ-TCAN epoch takes about 17 s on a two-core CPU. The full pipeline takes roughly 6 to 10 hours on such a machine. Making the tables and figures from the cached results takes under a minute.
   - Results can differ in the last digit because of library versions and CPU arithmetic.
