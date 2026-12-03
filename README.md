# Suspended Sediment Transport in the Alpine Rhine

**Magnitude, seasonality and tributary contributions, reconstructed from turbidity**

River Basin Erosion, ETH Zurich, autumn semester 2026, Theme 1, Group A
Rebecca Pulli · Li-Ling Tai · Maëlle Thelen · Matei Zainea
Supervisors: Sophia Demmel, Prof. Peter Molnar

All of the analysis is in a single notebook, [`RBE_Theme1_GroupA_analysis.ipynb`](RBE_Theme1_GroupA_analysis.ipynb).
GitHub shows it with all of its outputs and figures, so you can read it without running anything.

**One-page overview:** [Executive summary (PDF)](Executive_summary_GroupA.pdf)

<a href="Executive_summary_GroupA.pdf"><img src="figures/executive_summary_preview.png" alt="Executive summary" width="420"></a>

---

## The question

How much fine sediment does the Alpine Rhine carry, when does it move, and where does it come from?
Turbidity sensors record every few minutes, but sediment concentration (SSC) is measured only in a few
hand samples. We calibrated turbidity against those samples, rebuilt continuous SSC records, and
converted them to sediment loads for three stations:

| Station | River | Role | Record used |
|---|---|---|---|
| Diepoldsau | Alpine Rhine | outlet of the basin (6299 km²) | 2010 – Aug 2025 |
| Felsenbach | Landquart | tributary (Prättigau) | 2017 – Aug 2025 |
| Tiefencastel | Albula | tributary (Solis reservoir upstream) | 2010 – 19 Aug 2019 |

Haldenstein, Maienfeld, Domat/Ems and Chur are used for the travel times between stations.

## What the notebook does

| Section | Step |
|---|---|
| 0 | Load the raw discharge, turbidity and SSC series and check how complete they are |
| 1 | Calibrate turbidity → SSC with a power law per sensor (log-space fit, Duan bias correction) |
| 2 | Fill short gaps and test the gap filling on artificial gaps |
| 3 | Rebuild continuous SSC, and mark where it is extrapolated beyond the calibrated range |
| 4 | Worked example: the August 2023 flood, from turbidity to load |
| 5 | Annual loads and specific yields, with 95% confidence intervals |
| 6 | Seasonal and daily yields; how few days carry most of the load |
| 7 | Characteristic events: SSC peak + Q peak, SSC peak only, Q peak only |
| 8 | Travel times of floods between stations |
| Appendix I–XIII | Checks behind the choices (calibration filters, sensor changes, thresholds, hydropower cycles, …) |

## Main results

![Reconstructed SSC](figures/reconstructed_SSC_time_series.png)

- **A few days carry the load.** At Diepoldsau, half of the sediment passes in 1.8% of the days.
  For the Albula the figure is 2.7% and for the Landquart 5.6%.
  ![Cumulative yield](figures/cumulative_yield_vs_fraction_of_days.png)
- **Summer dominates.** At Tiefencastel, 86% of the load passes in June – August. The Rhine's discharge
  peaks in June, two months before the rain maximum in August, which is a snowmelt regime.
- **One flood can make the year.** The August 2023 flood carried about 4 Mt past Diepoldsau, which is about 60% of the 2023 load.
  Most of it is extrapolated beyond the calibrated range, so it is uncertain.
  ![Flood 2023](figures/flood_aug2023_turbidity_to_load.png)
- **Tributaries.** The Albula carries 1–4% of the Rhine's load at Diepoldsau.
  ![Annual yield](figures/annual_yield_and_tributary_share.png)
- **Event types.** Events where discharge and SSC peak together carry the most load at every station
  (35–44% of it). SSC peaks without a discharge peak are frequent but carry less. Discharge peaks
  without an SSC response are rare.
  ![Event types](figures/event_types_load_share_and_season.png)
- **Travel times.** Floods take about 1.8 h from Landquart to Maienfeld, about 7–8 h from Maienfeld or
  Domat/Ems to Diepoldsau, and less in summer.
  ![Travel times](figures/travel_times_between_stations.png)

## Caveats

- **Sensor changes.** Diepoldsau changed from NTU to BSTU turbidity in March 2019. The Landquart sensor
  read about 5× low from 13 Oct 2019 to 11 Aug 2024. The full records are kept, and the changes are
  marked in the figures. The low Landquart period is left out of the event and seasonal statistics.
- **Extrapolation.** The largest floods lie above the highest calibration sample. Those loads are
  marked in red in the figures and carry most of the uncertainty.
- **Before 2014,** FOEN rates the turbidity as unreliable, so it is shown in grey.

## Running it yourself

The raw data are **not** in this repository. They come from FOEN, the Canton of Graubünden and
MeteoSwiss, and are about 2 GB. See [`DATA.md`](DATA.md) for the files and the folder layout the
notebook expects.

```bash
pip install -r requirements.txt
jupyter lab RBE_Theme1_GroupA_analysis.ipynb
```

Put the data folders next to the notebook and run all cells. The notebook writes `figures/` and
`_cache/` itself. A full run takes a few minutes.

## Data sources

- **FOEN (Swiss Federal Office for the Environment):** discharge, turbidity and SSC samples.
  Available from [hydrodaten.admin.ch](https://www.hydrodaten.admin.ch).
- **Canton of Graubünden:** turbidity at Felsenbach, Haldenstein and Maienfeld, and the calibration
  samples at the Landquart.
- **MeteoSwiss:** rain, air temperature and snow depth (open government data).

## References

- Costa, A., Anghileri, D., & Molnar, P. (2018). Hydroclimatic control on suspended sediment dynamics
  of a regulated Alpine catchment: a conceptual approach. *Hydrol. Earth Syst. Sci.*, 22, 3421–3434.
- Duan, N. (1983). Smearing estimate: a nonparametric retransformation method. *J. Am. Stat. Assoc.*, 78, 605–610.
- van Hamel, A., et al. (2025). *Hydrol. Earth Syst. Sci.*: the event definition and the end-of-event rule.

## Licence

The code is released under the [MIT licence](LICENSE): anyone may use, change and share it, as long
as they keep the copyright notice. The licence covers our code and figures, not the raw data, which
remain with FOEN, the Canton of Graubünden and MeteoSwiss.
