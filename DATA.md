# Data

The raw data are not part of this repository. They are about 2 GB, and they belong to the agencies
that measured them. You can request them from the sources below, then put them next to the notebook
with exactly these folder and file names:

```
RBE_Theme1_GroupA_analysis.ipynb
Discharge/
├── Albula_Tiefencastel/2141_Discharge_1974-2025.csv
├── Landquart_Felsenbach/2150_Discharge_1981-2025.csv
├── Plessur_Chur/0185_Discharge_1974-2025.csv
├── Rhein_Diepoldsau/2473_Discharge_1984-2025.csv
└── Rhein_DomatEms/2602_Discharge_1989-2025.csv
Suspended_sediments/
├── Albula_Tiefencastel/2017_SSC_1992-2018_cleaned.csv
├── Albula_Tiefencastel/2141_Turbidity_2010-2019_CUS41.csv
├── Landquart_Felsenbach/ANU_calibration_samples.csv
├── Landquart_Felsenbach/LK04001216_Turbidity_2017-2025.csv
├── Rhein_Diepoldsau/1821_SSC_1984-2025.csv
├── Rhein_Diepoldsau/2473_Turbidity_NTU_2000_2019.csv
├── Rhein_Diepoldsau/2473_Turbidity_BSTU_2019_2025.csv
├── Rhein_Haldenstein/RH00400222_Turbidity_2017-2025.csv
└── Rhein_Maienfeld/RM00379222_Turbidity_2016-2025.csv
rain data/
├── ogd-nime_tic_d_historical.csv        daily snow depth (station TIC)
├── ogd-smn_srs_t_historical_2010-2019.csv        station SRS (626 m)
├── ogd-smn_srs_t_historical_2020-2029.csv
├── ogd-smn_lat_t_historical_2010-2019.csv        station LAT (1408 m)
├── ogd-smn_lat_t_historical_2020-2029.csv
├── ogd-smn_obr_t_historical_2010-2019.csv        station OBR (409 m)
└── ogd-smn_obr_t_historical_2020-2029.csv
```

| Folder | Source | Content |
|---|---|---|
| `Discharge/` | FOEN, hydrodaten.admin.ch (the number is the FOEN station number) | discharge |
| `Suspended_sediments/` (Diepoldsau, Tiefencastel) | FOEN | turbidity and manual SSC samples |
| `Suspended_sediments/` (Felsenbach, Haldenstein, Maienfeld) | Canton of Graubünden | turbidity and calibration samples |
| `rain data/` | MeteoSwiss open data (opendata.swiss) | hourly rain and air temperature, daily snow depth |
