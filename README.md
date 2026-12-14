<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="screenshots/hero-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="screenshots/hero-light.png" />
    <img src="screenshots/hero-light.png" width="100%" alt="Weather 2.0 adaptive sky hero showcase" />
  </picture>

  <br /><br />

  ![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3ddc84?style=flat-square&logo=android&logoColor=white)
  ![APK Size](https://img.shields.io/badge/APK-~248%20kB-2563eb?style=flat-square)
  ![Dependencies](https://img.shields.io/badge/Dependencies-0-0ea5e9?style=flat-square)
  ![Pure Java 17](https://img.shields.io/badge/Pure-Java%2017-f59e0b?style=flat-square)
  ![Canvas Skylines](https://img.shields.io/badge/Vector%20Skylines-20-8b5cf6?style=flat-square)
  ![Unit Tests](https://img.shields.io/badge/Unit%20Tests-151-10b981?style=flat-square)

  <p>
    A fast, zero-dependency native Android weather app built in Java purely on the Android SDK.<br />
    Animated atmospheric skies, 20 hand-drawn city skylines, rain radar, heat &amp; smog guidance, and home-screen widgets — all inside a <strong>248 kB</strong> APK.
  </p>
</div>

---

## Why 248 kB?

| | Typical weather app | Weather 2.0 |
| :--- | :--- | :--- |
| **Install size** | 50 – 120 MB | **~248 kB** (no bloat, no asset packs) |
| **Dependencies** | Play Services, ad SDKs, analytics, Compose/WebViews | **Zero** — compiled directly with `aapt2`, `javac`, `d8` |
| **UI & motion** | Static icon packs & heavy animation libraries | **Custom `Canvas` skies, charts & spring physics** at VSync |
| **Privacy** | Background location tracking & ad telemetry | **No ads, no trackers, no accounts** |

---

## See it in motion

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/motion-skies.gif" width="265" alt="Adaptive skies and live storm rain animation" /><br />
      <strong>Adaptive skies &amp; live weather motion</strong><br />
      <sub>Cross-fading across sunny Islamabad, live storm rain in Murree, starry Tokyo nights &amp; snowy Hunza</sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/motion-curve-morph.gif" width="265" alt="Interactive 24-hour curve morphing across Temp, Rain, Wind, UV" /><br />
      <strong>Interactive 24h curve &amp; metric morphing</strong><br />
      <sub>Tap or scrub hours along the cubic Bézier curve and smoothly morph across Temp, Rain, Wind &amp; UV</sub>
    </td>
  </tr>
</table>

---

## Screenshots

### Adaptive skies & scenarios

<table>
  <tr>
    <td align="center" width="33%">
      <img src="screenshots/01-sunny-day-light.png" width="250" alt="Sunny day in Islamabad (Light mode)" /><br />
      <strong>Sunny day · Islamabad</strong><br />
      <sub>Clear sky hero, Weather Brief &amp; “Should I…?”</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/02-clear-night-dark.png" width="250" alt="Clear night in Tokyo (Dark mode)" /><br />
      <strong>Clear night · Tokyo</strong><br />
      <sub>Starry night sky, dark mode &amp; tonight brief</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/03-storm-rain.png" width="250" alt="Thunderstorms in Murree" /><br />
      <strong>Thunderstorms · Murree</strong><br />
      <sub>Animated storm rain &amp; storm safety guidance</sub>
    </td>
  </tr>
</table>

### Health, forecasts & daily tools

<table>
  <tr>
    <td align="center" width="33%">
      <img src="screenshots/04-heat-smog-aqi.png" width="250" alt="Heat risk and smog guidance in Lahore" /><br />
      <strong>Heat &amp; smog · Lahore</strong><br />
      <sub>Heat index, wet-bulb window &amp; AQI mask advice</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/05-hourly-daily-forecast.png" width="250" alt="24-hour interactive curve and 10-day forecast" /><br />
      <strong>24h curve &amp; 10-day forecast</strong><br />
      <sub>Scrubbable Temp/Rain/Wind/UV curve &amp; range bars</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/06-conditions-prayer.png" width="250" alt="Prayer times and Faisal Mosque skyline" /><br />
      <strong>Prayer times &amp; skylines</strong><br />
      <sub>On-device prayer times, outlook &amp; Faisal Mosque</sub>
    </td>
  </tr>
</table>

### Radar, multi-city & widgets

<table>
  <tr>
    <td align="center" width="33%">
      <img src="screenshots/07-rain-radar.png" width="250" alt="RainViewer and OpenStreetMap radar" /><br />
      <strong>Rain radar</strong><br />
      <sub>Pinch-to-zoom RainViewer sweeps &amp; playback</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/08-city-comparison.png" width="250" alt="Compare saved cities sheet" /><br />
      <strong>Compare cities</strong><br />
      <sub>Side-by-side temps, local times, rain &amp; AQI badges</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/09-widgets.png" width="250" alt="Home-screen weather widgets" /><br />
      <strong>Home-screen widgets</strong><br />
      <sub>Current, Forecast, Clock &amp; Lock Screen styles</sub>
    </td>
  </tr>
</table>

---

## 20 hand-drawn Canvas skylines

<p align="center">
  <img src="screenshots/skylines-strip.png" width="100%" alt="Vector city skylines for Islamabad, Lahore, Hunza and Murree" />
</p>

Every saved location pairs with a custom vector landmark drawn directly on `Canvas` — including **Islamabad** (Faisal Mosque), **Lahore** (Minar-e-Pakistan), **Karachi** (Mazar-e-Quaid), **Peshawar** (Bab-e-Khyber), **Multan**, **Faisalabad**, **Quetta**, **Hunza** (Rakaposhi &amp; Baltit Fort), **Murree**, **Swat**, **Dubai**, **Makkah**, **Madinah**, **Istanbul**, **London**, **Paris**, **New York**, **Tokyo**, **Sydney**, and **Riyadh**.

<details>
<summary><strong>More screens:</strong> Visual conditions grid, 24h AQI &amp; ERA5 normals, and Settings</summary>
<br />
<table>
  <tr>
    <td align="center" width="33%">
      <img src="screenshots/10-conditions-grid.png" width="250" alt="Conditions grid, AQI 42 and Compared with usual card" /><br />
      <strong>Conditions, AQI &amp; ERA5 normal</strong><br />
      <sub>Humidity, pressure arc, good air &amp; 10-year comparison</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/11-aqi-climate.png" width="250" alt="6-card conditions grid and Unhealthy AQI 188 breakdown" /><br />
      <strong>Unhealthy AQI breakdown</strong><br />
      <sub>Wind compass, UV bar, best/worst outside hours &amp; pollutants</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/12-settings.png" width="250" alt="Weather 2.0 Settings sheet" /><br />
      <strong>Units, alerts &amp; layout</strong><br />
      <sub>Metric/imperial units, ECMWF/GFS, METAR &amp; card ordering</sub>
    </td>
  </tr>
</table>
</details>

---

## Architecture & data flow

```mermaid
flowchart LR
    subgraph Sources["Weather & Observation Feeds"]
        OM["Open-Meteo<br/>Forecast · 15-min · ERA5"]
        CAMS["Open-Meteo CAMS<br/>US AQI & Pollutants"]
        METAR["Aviation Weather<br/>METAR Stations"]
        RV["RainViewer + OSM<br/>Radar & Map Tiles"]
        PMD["PMD Alert Hub<br/>CAP XML Warnings"]
    end

    STORE["WeatherStore<br/>Atomic JSON Cache · Striped Locks"]

    subgraph Surfaces["Native Android Surfaces"]
        UI["MainActivity<br/>SkyArt · Curves · 20 Skylines"]
        RADAR["RadarActivity<br/>Pinch-Zoom Map & Timeline"]
        WIDGETS["WeatherWidget & Tile<br/>4 Widgets · Lock · QS Tile"]
        JOBS["WidgetRefresh (JobScheduler)<br/>Heat · Smog · Rain · Briefing"]
    end

    OM --> STORE
    CAMS --> STORE
    METAR --> STORE
    PMD --> JOBS
    RV --> RADAR
    STORE --> UI
    STORE --> WIDGETS
    STORE --> JOBS
```

---

## What you can do

- **Swipe & compare cities:** Swipe horizontally across the hero to switch between saved locations, or open **Compare** to scan local times, temperatures, rain chances, and AQI across every saved city at once.
- **Weather Brief & “Should I…?”:** Time-aware daily summaries paired with quick yes/no verdicts for carrying an umbrella, hanging laundry, walking, exercising outside, sunscreen, and washing the car.
- **Heat & smog protection:** NWS heat-index and Stull wet-bulb risk levels with an avoid-outdoors window, plus configurable US AQI alerts (`100+`/`150+`/`200+`), 24-hour AQI trends, and cleanest/dirtiest hours outside.
- **Interactive charts & 10-day drill-down:** Scrub or tap along the 24-hour curve (`Temp`, `Rain`, `Wind`, `UV`) and tap any day in the 10-day forecast for hourly breakdowns.
- **Conditions, ERA5 normals & prayer times:** Visual cards for wind compass, UV spectrum, humidity/dew point, pressure trend, visibility, 10-year ERA5 climate comparisons, moon phase, and on-device prayer times.
- **Radar, widgets & Quick Settings tile:** Full-bleed OpenStreetMap + RainViewer radar with timeline playback, four home-screen/lock-screen widget styles, and a Quick Settings tile showing live temperature.

## How it works

- **Sky, charts & skylines.** The app draws its own animated sky scenes, 20 vector city landmarks, and forecast charts. Sky animations pause automatically in Battery Saver or when system animations are disabled.
- **Weather data & calibration.** Forecasts and 10-year ERA5 normals come from Open-Meteo, air quality from CAMS, optional nearby METAR station readings from Aviation Weather Center, and observed radar sweeps from RainViewer. Cached observations are clearly labelled.
- **Background refresh & alerts.** Widgets, lock-screen notifications, morning briefings, and optional Pakistan PMD warnings run via Android’s `JobScheduler` without requiring Google Play Services.

The app supports Android 8.0 and later. The current APK is about 248 kB.

This repository is a public project walkthrough. For questions or a demo, [email Usama](mailto:usamanvd@gmail.com?subject=Weather%202.0).
