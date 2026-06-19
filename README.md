# Altitude Info

Android app that displays real-time altitude readings from multiple sources: barometric sensor, GPS, and weather API.

## Features

- Five altitude models side-by-side (barometric formulas + GPS MSL/WGS84)
- QNH fetched automatically from Open-Meteo (no API key required)
- Tap any row for an explanation of the field, its formula, accuracy rating, and recommended use case
- Graceful degradation: shows N/A when barometer, GPS, or internet is unavailable

## Requirements

- Android API 31+ (minSdk); API 34+ recommended for GPS MSL altitude
- Device with barometer (optional — GPS altitudes work without one)
- `ACCESS_FINE_LOCATION` permission granted at runtime

## Altitude Models

| Model | Formula | Source |
|-------|---------|--------|
| Simplified / Android Built-in | `44330 × (1 − (P/P₀)^(1/5.255))` | Barometer |
| ISA Barometric | Full ICAO troposphere with lapse rate | Barometer |
| Hypsometric | `(287.05 × T / g) × ln(P₀/P)` | Barometer + temperature |
| GPS MSL | `location.getMslAltitudeMeters()` (EGM96, API 34+) | Raw GPS |
| GPS WGS84 | `location.getAltitude()` | Fused location |

## Architecture

Single-screen MVVM with Jetpack Compose. `SensorRepository` bridges Android callbacks to Kotlin `callbackFlow`s. `AltitudeViewModel` orchestrates sensor data and periodic QNH fetches. `AltitudeCalculator` is a pure object with no Android dependencies.

## Changelog

### 1.4 (versionCode 4)
- Barometer no longer required to install. Devices without one show a warning icon (⚠) on barometric fields; tapping explains the sensor is unavailable. GPS altitudes remain fully functional.

### 1.3 (versionCode 3)
- Sensor flows throttled to 1 Hz via `sample(1.seconds)` — reduces unnecessary UI recompositions

### 1.2 (versionCode 2)
- Full unit test suite: `AltitudeCalculator`, `AltitudeCalculatorRecalculate`, `WeatherRepository`, `AltitudeViewModel`

### 1.1 (versionCode 1)
- Runtime `ACCESS_FINE_LOCATION` permission request
- Release signing via `keystore.properties` for Play Store distribution

## Privacy

This app collects no personal data. See the full [Privacy Policy](https://miguelovergara.github.io/Altitude-privacy-policy/).
