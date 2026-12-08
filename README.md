# LEO downlink per pass and SNR anomaly flagging

A small, self-contained study of two questions satellite operators face on every ground-station pass:

1. **How much data can a pass bring down?** It depends on pass geometry, weather, and whether the link adapts its modulation and coding (ACM).
2. **When received SNR drops, is it expected (low elevation, rain) or abnormal (interference, jamming, hardware)?**

Everything uses physics-based models and **simulated** telemetry. No operator data is used.

## Results (simulation)

| Pass max elevation | Fixed worst-case MODCOD | Adaptive MODCOD, clear | Adaptive, heavy rain |
|---|---|---|---|
| 15° | 1.7 GB | 3.4 GB | 2.8 GB |
| 30° | 2.6 GB | 6.9 GB | 6.1 GB |
| 60° | 2.9 GB | 10.2 GB | 9.4 GB |
| 85° | 2.9 GB | 11.1 GB | 10.2 GB |

![Data per pass](figures/data_per_pass.png)

**Anomaly flagging:** subtracting the physics-predicted Es/N0 before looking for drops detected **74%** of injected fault events with near-zero false-alarm time, compared with **60%** detection and 0.8% false-alarm time for a fixed SNR threshold (40 simulated passes, 81 injected events). Faults are synthetic 2–8 dB dips lasting 20–90 s; missed events tend to be shallower (median ≈4.4 dB vs ≈6.2 dB for detected ones).

![Anomaly example](figures/anomaly_example.png)

## Method
- **Pass geometry:** spherical Earth, 550 km circular orbit, 10° elevation mask.
- **Link budget:** X-band 8.2 GHz, EIRP 10 dBW, ground G/T 20 dB/K, 100 Msym/s; Es/N0 = EIRP − FSPL − atmospheric loss + G/T − k − 10·log10(Rs).
- **Atmosphere:** ITU-R gas, cloud, rain and scintillation losses via [`itur`](https://github.com/inigodelportillo/ITU-Rpy) for a station at 47.6° N, 122.3° W with a 3.7 m dish; clear (5%), cloudy (1%) and heavy-rain (0.1%) exceedance levels.
- **Throughput:** subset of DVB-S2 MODCODs (ETSI EN 302 307 ideal thresholds) plus a 1 dB implementation margin; the fixed link uses the MODCOD that closes at 10° in heavy rain.
- **Anomaly detection:** simulated telemetry = prediction + slow drift + noise, with injected faults; compares a fixed threshold to a rolling robust z-score on the measured-minus-predicted residual.

All parameters are defined at the top of the notebook and can be changed.

## Run it
**Google Colab:** upload the notebook, add a cell with `!pip install itur`, then *Runtime → Run all*.

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook downlink_per_pass_and_snr_anomaly_study.ipynb
```

## Files
- `downlink_per_pass_and_snr_anomaly_study.ipynb`: full analysis with code and outputs
- `summary.pdf`: one-page summary
- `figures/`: charts exported from the notebook

## Limitations
Simplified pass geometry, assumed link parameters, a subset of MODCODs, and simulated telemetry with synthetic faults. With real pass logs, the next steps are calibrating the prediction per ground station and validating the detector against labeled events.

---
Mounapriya Venkatesan Jayasankari · M.S. Space Studies (Aerospace Engineering), Rice University
