# Weather 2.0

A lightweight, zero-dependency native Android weather app built in Java purely on the Android SDK. It draws its own atmospheric sky scenes, charts, and 20 city skylines, adapting to the live weather and time of day.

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

## What you can do

- **Swipe & compare cities:** Swipe horizontally across the hero to switch between saved locations, or open **Compare** to scan local times, temperatures, rain chances, and AQI across every saved city at once.
- **Weather Brief & “Should I…?”:** Time-aware daily summaries paired with quick yes/no verdicts for carrying an umbrella, hanging laundry, walking, exercising outside, sunscreen, and washing the car.
- **Heat & smog protection:** NWS heat-index and Stull wet-bulb risk levels with an avoid-outdoors window, plus configurable US AQI alerts, 24-hour AQI trends, and cleanest/dirtiest hours outside.
- **Interactive charts & 10-day drill-down:** Scrub or tap along the 24-hour curve (`Temp`, `Rain`, `Wind`, `UV`) and tap any day in the 10-day forecast for hourly breakdowns.
- **Conditions, ERA5 normals & prayer times:** Visual cards for wind compass, UV spectrum, humidity/dew point, pressure trend, visibility, 10-year ERA5 climate comparisons, moon phase, and on-device prayer times.
- **Radar, widgets & Quick Settings tile:** Full-bleed OpenStreetMap + RainViewer radar with timeline playback, four home-screen/lock-screen widget styles, and a Quick Settings tile showing live temperature.

## How it works

- **Sky, charts & skylines.** The app draws its own animated sky scenes, 20 vector city landmarks (including Islamabad, Lahore, Karachi, Hunza, Murree, Swat, Tokyo, London, Paris, New York, Dubai, and more), and forecast charts. Sky animations pause automatically in Battery Saver or when system animations are disabled.
- **Weather data & calibration.** Forecasts and 10-year ERA5 normals come from Open-Meteo, air quality from CAMS, optional nearby METAR station readings from Aviation Weather Center, and observed radar sweeps from RainViewer. Cached observations are clearly labelled.
- **Background refresh & alerts.** Widgets, lock-screen notifications, morning briefings, and optional Pakistan PMD warnings run via Android’s `JobScheduler` without requiring Google Play Services.

The app supports Android 8.0 and later. The current APK is about 248 kB.

This repository is a public project walkthrough. For questions or a demo, [email Usama](mailto:usamanvd@gmail.com?subject=Weather%202.0).
