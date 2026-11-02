# Altitude Info

Android app that displays real-time altitude readings from multiple sources: barometric sensor, GPS, and weather API.

## Features

- Four altitude models (barometric formulas + GPS MSL/WGS84), ranked from most to least precise
- QNH fetched automatically from Open-Meteo (no API key required)
- Tap any row — including the "Open-Meteo" section header — for an explanation of the field, its formula, accuracy rating, and recommended use case
- "Refresh QNH" button shows live fetch status by color: blue (idle), yellow (fetching), green (success), red (failed)
- Graceful degradation: shows N/A when barometer, GPS, or internet is unavailable

## Requirements

- Android API 31+ (minSdk); API 34+ recommended for GPS MSL altitude
- Device with barometer (optional — GPS altitudes work without one)
- `ACCESS_FINE_LOCATION` permission granted at runtime

## Altitude Models

Shown in the app from **most to least precise**:

| Model | Formula | Source | Why it ranks here |
|-------|---------|--------|--------------------|
| GPS MSL | `location.getMslAltitudeMeters()` (EGM96, API 34+) | Raw GPS | Tied directly to mean sea level, independent of weather data |
| Hypsometric | `(287.05 × T_mean / g) × ln(P₀/P)`, T_mean iterated from measured temperature | Barometer + temperature | Best barometric model — corrects for real air temperature |
| Simplified / ISA / Android Built-in | `44330 × (1 − (P/P₀)^(1/5.255))` | Barometer | Assumes standard-atmosphere temperature (15 °C); all three implementations agree to under 0.5 m |
| GPS WGS84 | `location.getAltitude()` | Fused location | Same raw GPS precision as GPS MSL, but an uncorrected geoid offset (20–100 m) makes it the least reliable *altitude* figure |

`ISA Barometric` and `Android Built-in` are computed internally for parity/testing but share the "Simplified / ISA / Android Built-in" row, since all three agree to well under 0.5 m.

## Architecture

Single-screen MVVM with Jetpack Compose. `SensorRepository` bridges Android callbacks to Kotlin `callbackFlow`s. `AltitudeViewModel` orchestrates sensor data and periodic QNH fetches. `AltitudeCalculator` is a pure object with no Android dependencies.

## Changelog

### 1.4 (versionCode 4)
- Barometer no longer required to install. Devices without one show a warning icon (⚠) on barometric fields; tapping explains the sensor is unavailable. GPS altitudes remain fully functional.
- Altitude list reorganized into a single card ordered by precision (GPS MSL → Hypsometric → Simplified/ISA/Android Built-in → GPS WGS84), replacing the previous "Barometric Altitudes"/"GPS Altitudes" sections.
- Fixed a bug in the ISA Barometric formula that grew with altitude (up to +94 m at 2000 m, invisible near sea level); it's now numerically identical to Simplified and shares its row. Hypsometric was also refined to use the air column's mean temperature instead of surface temperature alone.
- "QNH (Open-Meteo)" section renamed to "Open-Meteo" and made tappable; "Sensors" renamed to "Device Sensors".
- "Refresh QNH" button now shows live fetch status by color (blue/yellow/green/red), reacting to manual refreshes and automatic background fetches alike.

### 1.3 (versionCode 3)
- Sensor flows throttled to 1 Hz via `sample(1.seconds)` — reduces unnecessary UI recompositions

### 1.2 (versionCode 2)
- Full unit test suite: `AltitudeCalculator`, `AltitudeCalculatorRecalculate`, `WeatherRepository`, `AltitudeViewModel`

### 1.1 (versionCode 1)
- Runtime `ACCESS_FINE_LOCATION` permission request
- Release signing via `keystore.properties` for Play Store distribution

## Privacy

This app collects no personal data. See the full [Privacy Policy](https://miguelovergara.github.io/Altitude-privacy-policy/).
