# Forecast-Aware Multi-Intersection Traffic Signal Control

A research-oriented traffic signal control project that combines **Kaggle traffic forecasting, Random Forest regression, SUMO microscopic simulation, TraCI, and a shared Deep Q-Network (DQN)**. The system uses historical hourly demand to shape simulated traffic, learns short-interval approach arrivals from SUMO observations, and evaluates prediction-assisted signal control against conventional baselines.

> **Scope:** This is an academic simulation project. It does not connect to, communicate with, or control real-world traffic lights.

## Overview

The project brings together two forecasting layers and a multi-intersection controller:

1. **Hourly demand forecasting:** A Random Forest model learns the next-hour vehicle count from the Kaggle traffic time series, using lagged counts and time-derived features. Its output supplies a relative demand profile to the SUMO scenario.
2. **Short-interval arrival forecasting:** A separate model is first bootstrapped from generated starter data, then retrained using directional vehicle-arrival observations collected from SUMO detectors. This model predicts arrivals over 10-second intervals.
3. **Multi-intersection control:** One shared DQN policy controls the eligible four-approach intersections. Its state includes local queues, predicted arrivals, waiting time, phase age, neighboring traffic pressure, and emergency-approach indicators. The policy chooses whether to keep the current phase or request the opposite phase.
4. **Signal safety layer:** The controller applies green-time bounds and yellow/all-red clearance logic around phase changes. Emergency-vehicle priority is also represented in the simulation.
5. **Benchmarking:** The prediction-assisted DQN is compared with fixed-time control and a queue-adaptive controller that does not use arrival predictions.

## System workflow

```text
Kaggle hourly traffic dataset
           |
           v
 Random Forest demand forecaster
           |
           v
 Relative hourly demand profile -------------------+
                                                    |
                                                    v
 SUMO 4 x 4 road grid --> TraCI observations --> Arrival predictor
          |                                         |
          |                                         v
          +------------------------------> Shared multi-intersection DQN
                                                    |
                                                    v
                                   Safety checks + signal phase control
                                                    |
                                                    v
                                    SUMO evaluation and benchmark metrics
```

The SUMO scenario generated in the recorded run contained a **4 x 4 grid**, with **16 controlled four-approach intersections**, **643 generated vehicles**, and **9 emergency-class vehicles**. The notebook discovers eligible intersections from the generated network rather than treating the Kaggle sensor IDs as compass directions.

## Dataset

The hourly forecasting component uses the [Traffic Prediction Dataset by fedesoriano on Kaggle](https://www.kaggle.com/datasets/fedesoriano/traffic-prediction-dataset).

| Item | Details |
|---|---|
| Fields | `DateTime`, `Junction`, `Vehicles`, `ID` |
| Observations | 48,120 hourly records |
| Date range in the recorded run | 2015-11-01 to 2017-06-30 |
| Monitored series | Junction IDs 1, 2, 3, and 4 |
| Validation | Chronological 80/20 split within each junction series |

**Important data distinction:** Kaggle's `Junction` values identify four monitored sensor series. They are **not** North, East, South, and West labels. The directional arrival features used by the SUMO controller come from the simulated network and its detector observations.

The Kaggle dataset is downloaded at runtime and is not included in this package. You can provide it by uploading `traffic.csv`, or by uploading your own Kaggle API token (`kaggle.json`) to the temporary Colab session.

## Results from the recorded notebook run

### Hourly Kaggle forecast

| Metric | Holdout result |
|---|---:|
| MAE | 3.2402 vehicles |
| RMSE | 5.1703 vehicles |
| R² | 0.9635 |
| Training rows | 38,418 |
| Holdout rows | 9,606 |

The Random Forest was configured with 220 estimators. These numbers are from the notebook's saved chronological holdout run; rerunning the notebook may produce different results if the data or environment changes.

### Short-interval arrival model

| Training data | Holdout MAE |
|---|---:|
| Generated starter observations (bootstrap model) | 0.745 vehicles per 10-second interval |
| SUMO detector observations (final model) | 0.099 vehicles per 10-second interval |

The final model was trained on 360 directional arrival-count intervals collected across two SUMO warm-up episodes. These are simulation-derived observations, not measurements from physical road sensors.

### SUMO controller benchmark

The notebook evaluated three policies over **3 episodes of 600 simulated seconds each**, using matching seeds and route demand. The table reports the mean values saved by that run.

| Policy | Mean queue (vehicles) ↓ | Mean delay (s) ↓ | Departed vehicles | Completed trips |
|---|---:|---:|---:|---:|
| **Prediction-assisted DQN** | **6.301** | **17.665** | 214 | **157** |
| Queue-adaptive, no prediction | 8.699 | 24.389 | 214 | 154 |
| Fixed-time | 11.250 | 31.542 | 214 | 151 |

In this run, the prediction-assisted DQN reduced mean queue and mean delay by approximately **44% compared with fixed-time control**, and by approximately **27.6% compared with queue-adaptive control without prediction**. These are results from a short simulation benchmark, not guarantees of performance on other networks or real roads.

## Visual results

### Kaggle traffic data exploration

**Monthly traffic trend**

![Monthly average observed vehicles by junction](assets/kaggle_monthly_trend.webp)

**Average hourly traffic profile**

![Average hourly traffic by junction](assets/kaggle_hourly_profile.webp)

**Vehicle-count distribution across monitored junctions**

![Hourly vehicle count distribution by junction](assets/kaggle_vehicle_distribution.webp)

### Hourly forecast validation

**Actual vs. predicted counts on the chronological holdout**

![Hourly holdout forecast by junction](assets/kaggle_holdout_forecast.webp)

**Absolute forecast error distribution**

![Absolute error histogram](assets/kaggle_error_distribution.webp)

**Random Forest feature importance**

![Feature importance for the hourly traffic forecaster](assets/kaggle_feature_importance.webp)

### SUMO learning and evaluation

**DQN training curves**

![SUMO DQN training reward and mean queue curves](assets/sumo_training_curves.webp)

**Controller benchmark comparison**

![SUMO comparison of mean queue, estimated delay, and completed trips](assets/sumo_evaluation_comparison.webp)

## Run the project in Google Colab

The supplied notebook is [`notebooks/Traffic_RL_Google_Colab.ipynb`](notebooks/Traffic_RL_Google_Colab.ipynb). Run its cells from top to bottom.

1. Open the notebook in Google Colab.
2. Run the first setup cell. It installs SUMO, SUMO tools, TraCI, `sumolib`, and the Kaggle CLI, then checks that the SUMO binaries are available.
3. When prompted, upload the companion project ZIP. The notebook looks for a project directory containing `sumo_train.py` and installs its `requirements-colab.txt` file. The Python source bundle is separate from this notebook and must be included with your project distribution.
4. When prompted for the data, upload either `kaggle.json` or the Kaggle dataset file named `traffic.csv`.
5. Continue through the notebook in order to inspect the hourly data, train the forecasting models, build the SUMO scenario, collect SUMO observations, train the DQN, evaluate the three controllers, and run the demo.
6. The final notebook cells gather models, CSV logs, and result plots into `artifacts/traffic_rl_sumo_outputs.zip` for download.

### Credentials

- Create `kaggle.json` from your Kaggle account settings only when using the Kaggle API download path.
- The notebook places the token in the temporary Colab runtime and restricts its file permissions.
- **Never commit `kaggle.json`, API keys, or other credentials to GitHub.**
- Alternatively, upload `traffic.csv` directly and skip the API token.

## Local SUMO demo

The notebook's documented Windows GUI command is:

```bash
python sumo_demo.py --gui --duration 300 --delay-ms 120
```

The notebook also runs a headless demo in Colab:

```bash
python sumo_demo.py --duration 180 --seed 9
```

A desktop display is generally not available in a standard Colab runtime, so use the headless command there.

## Outputs

The notebook writes generated files under `artifacts/`. Depending on which cells have completed, these include:

- `kaggle_traffic_forecaster.joblib` — hourly Random Forest model.
- `kaggle_holdout_predictions.csv` — hourly holdout targets, predictions, and absolute errors.
- `traffic_predictor.joblib` — SUMO-trained short-interval arrival model.
- `traffic_predictor_bootstrap.joblib` — bootstrap arrival model trained from starter observations.
- `dqn_sumo_multi_agent.pt` — trained shared DQN policy.
- `sumo_training_history.csv` and `sumo_training_curves.png` — training log and plot.
- `sumo_evaluation_episodes.csv` and `sumo_evaluation_summary.csv` — per-episode and aggregated benchmark metrics.
- `sumo_evaluation_comparison.png` — controller comparison plot.
- `sumo_traffic_history.csv` — directional arrivals collected from SUMO.

The notebook packages the trained models, selected CSV files, and plots into `artifacts/traffic_rl_sumo_outputs.zip`.

## Limitations and research notes

- The DQN training run shown here used 15 episodes. This is an initial experiment, not evidence that the policy has converged.
- The reported controller comparison covers only three 600-second evaluation episodes. Run more episodes and multiple random seeds before drawing strong conclusions.
- The SUMO network and its traffic demand are simulated. The generated starter observations and SUMO detector counts must not be described as real-world sensor measurements.
- The Kaggle demand forecaster provides a relative hourly demand profile; it does not supply turn-level or compass-direction observations for the simulated intersections.
- The project uses a simplified intersection/controller setup. Pedestrian phases, detailed turn-specific movements, local road calibration, and deployment constraints are not established by these experiments.
- Emergency-vehicle priority is evaluated only under the assumptions encoded in the simulation.
- SUMO is a microscopic traffic simulator; TraCI is the interface used to read simulation state and change signal programs.

## References

- [Kaggle — Traffic Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/traffic-prediction-dataset)
- [SUMO documentation](https://sumo.dlr.de/docs/)
- [SUMO TraCI documentation](https://sumo.dlr.de/docs/TraCI/)
- [SUMO traffic light documentation](https://sumo.dlr.de/docs/Simulation/Traffic_Lights.html)

---

*For research and educational use only. Validate thoroughly in simulation before considering any real-world application.*
