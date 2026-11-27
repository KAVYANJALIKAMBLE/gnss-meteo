# gnss-meteo
Turn satellite signal delay into a rain forecast. GNSS meteorology web app: ZTD to PWV to rain nowcast, with CSV upload, validation and live simulation. Single-file, runs in the browser.

# GNSS·METEO

**Turn satellite signal delay into a rain forecast.**

A single-file web app that converts GNSS tropospheric delay (ZTD) and surface weather into precipitable water vapour (PWV), then estimates rain probability and rain rate. Built for the ADCET Ashta ground station (16.95° N, 74.41° E, 560 m) as part of an RTL-SDR and GNSS meteorology project.

**Live demo:** _add your Render URL here_

## Features

- **Live monitor:** animated dashboard with four simulated scenarios (monsoon build-up, rapid storm inflow, clear sky, pre-monsoon humid). It shows PWV, rain probability, rain rate, ZTD split into ZHD and ZWD, a rain-probability gauge, a simulated satellite skyplot and a rolling chart.
- **Upload CSV:** drop in a weather or GNSS station file and get a full prediction log, summary cards, charts with hover tooltips, and an export of all predictions as CSV.
- **Validation:** if your file contains observed rain (`rain_rate_mmh` or `rain_flag`), the app reports accuracy, F1, ROC AUC and rain-rate MAE. It also draws a confusion matrix, an ROC curve and a predicted-vs-observed chart.
- **Fit to your data:** one button refits the rain model on the first 70% of your rows and reports accuracy on the held-out last 30%.
- **Single prediction:** enter one set of readings and get PWV, rain probability, rain rate and a condition.
- **Physics tab:** the equations used, shown step by step.
- **UI:** light and dark themes, animated charts, and reduced-motion support.

All processing happens in the browser. Uploaded files are never sent to a server.

## How it works

| Step | Equation |
| --- | --- |
| Hydrostatic delay | `ZHD = 0.0022768 · Ps / (1 − 0.00266·cos 2φ − 0.00028·H)` (H in km) |
| Wet delay | `ZWD = ZTD − ZHD` |
| Mean atmospheric temperature | `Tm = 70.2 + 0.72 · Ts` (Bevis, Ts in kelvin) |
| Conversion factor | `Π = 10⁶ / [ρw · Rv · (k3/Tm + k2′) · 0.01]`, with ρw = 1000, Rv = 461.5, k3 = 3.739e5, k2′ = 22.1 |
| Water vapour | `PWV = Π · ZWD · 1000` (mm) |
| Surface-only fallback | `ZWD = 0.002277 · (1255/T + 0.05) · e` |

Rain probability is a logistic model on five features: PWV, PWV change per hour, relative humidity, 3-hour pressure change and temperature. Rain rate is a linear fit applied when probability is 50% or higher.

## CSV format

Minimum columns: `timestamp`, `temp`, `humidity`, `pressure`, and either `ztd` or `pwv`. If neither `ztd` nor `pwv` is present, water vapour is estimated from surface weather, which is less accurate.

| Column | Meaning |
| --- | --- |
| `timestamp` | date and time, for example `2026-07-01 06:00:00` |
| `temp` | air temperature, °C |
| `humidity` | relative humidity, % |
| `pressure` | surface pressure, hPa |
| `ztd` | zenith total delay, m |
| `pwv` | precipitable water vapour, mm (optional if `ztd` is given) |
| `rain_rate_mmh` or `rain_flag` | observed rain, used only for validation |

Other columns are ignored. A sample file, `gnss_meteo_ashta_custom_dataset.csv`, has 1,080 hourly rows.

## Quick start

No build step and no dependencies.

```bash
git clone https://github.com/<your-username>/gnss-meteo.git
cd gnss-meteo
# open index.html in a browser, or serve it locally:
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy on Render

1. Push this repo to GitHub.
2. On Render, choose **New + → Static Site** and select the repo.
3. Leave **Build Command** empty and set **Publish Directory** to `.`
4. Click **Create Static Site**.

Render redeploys automatically on every commit.

## Project structure

```
index.html                              the whole app (HTML, CSS, JavaScript)
gnss_meteo_ashta_custom_dataset.csv     sample dataset
README.md
```

## Limitations

- The Live tab is a physics simulation. A browser cannot read an RTL-SDR dongle directly.
- The default rain model was fitted on a synthetic dataset, so its accuracy on real weather is unproven. For real results, upload station data with observed rain and use **Fit model to this file**, or refit on RTKLIB ZTD with IMD rain-gauge records.
- The model uses a fixed 50% threshold and a small feature set. It is a nowcasting demo, not an operational forecast.

## Roadmap

- Live RTL-SDR and `rtl_433` feed through a small Python (FastAPI) backend
- Real RTKLIB ZTD ingestion
- PDF report export

## Team

- Kavyanjali Kishor Kamble (AI & DS)
- Varad Santoshkumar Bhandare (AI & DS)
- Palak Sharma (Electrical Engineering)

Faculty guide: Mr. P. D. Patil

Annasaheb Dange College of Engineering and Technology, Ashta (affiliated to Shivaji University, Kolhapur)

## References

1. Saastamoinen, J. (1972). Atmospheric correction for the troposphere and stratosphere in radio ranging of satellites.
2. Bevis, M. et al. (1992). GPS meteorology: remote sensing of atmospheric water vapor using the Global Positioning System. *Journal of Geophysical Research*, 97(D14).
3. Li, L. et al. (2022). An improved method for rainfall forecast based on GNSS-PWV. *Atmospheric Research*, 270.
4. Aichinger-Rosenberger, M. et al. (2023). MPG-NET: a low-cost, multi-purpose GNSS co-location station network for environmental monitoring. *Measurement*, 220.



