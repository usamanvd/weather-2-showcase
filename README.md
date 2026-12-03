# Weather 2.0

A native Android weather app that draws the sky for your location and lets you inspect the forecast hour by hour. Built in Java with the Android SDK.

## What you can do

- Swipe between saved cities and see a sky that changes with the weather and time of day.
- Tap an hour to check precipitation, wind and feels-like temperature. Open a day in the 10-day forecast for a closer look.
- Replay recent rainfall on the radar and check air quality before heading out.
- Put current conditions or the forecast on your home screen with an Android widget.

## How it works

- **Sky and charts.** The app draws its own sky scenes and forecast charts. Sky animations pause when Battery Saver is on or system animations are disabled.
- **Weather data.** Forecasts come from Open-Meteo, and observed radar frames come from RainViewer. The app labels cached observations so it’s clear when readings were last updated.
- **Widget refresh.** Widgets use Android’s background job scheduler. Android can defer refreshes during standby, low battery or a network outage.

The app supports Android 8.0 and later. The current APK is about 213 kB.

This repository is a public project walkthrough. For questions or a demo, [email Usama](mailto:usamanvd@gmail.com?subject=Weather%202.0).
