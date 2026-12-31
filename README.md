# EarthLens — Global Observatory

Interactive 3D global observatory built with [Globe.gl](https://globe.gl/) and `topojson-client`, combining live telemetry feeds with modeled country baselines.

**Live Site:** https://tahmidr914-maker.github.io/earthlens/

## Lenses
- **Births / sec** — Real-time modeled birth pulse rate (UN baseline)
- **Water Usage** — Freshwater withdrawal rates (FAO / World Bank baseline)
- **Smoking Rates** — Adult smoking prevalence (WHO baseline)
- **Crime Rates** — Intentional homicide index per 100k (UNODC baseline)
- **Incarceration** — Incarceration density per 100k (World Prison Brief baseline)
- **ISS & Kp** — Live ISS ground track & NOAA SWPC planetary Kp index
- **Renewables** — Renewable electricity share (IRENA / Ember baseline)
- **Life Expectancy** — Life expectancy at birth (WHO / UN WPP baseline)
- **Earthquakes** — Live rolling 24-hour USGS GeoJSON seismic feed

## Data Notes
- **Live feeds:** USGS Earthquake GeoJSON (`all_day`), `wheretheiss.at` (ISS), and NOAA SWPC (`planetary_k_index_1m.json`), with automatic fallbacks if an endpoint is unreachable.
- **Modeled & estimated values:** Country metrics use modeled baselines for featured countries. Clicking a map polygon for another known country can show a labeled regional estimate (`Est.`), while unknown typed searches are rejected with a not-found status.

## Deployment
Static single-file app (`index.html`) hosted via **GitHub Pages** from `main` (`/ (root)`).
