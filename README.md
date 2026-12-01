# Weatherly

A responsive weather app that shows current conditions for cities around the world using live data from Open-Meteo.

Part of MiniLab — a collection of hands-on technical learning projects.

Category: APIs & Integrations
Learning Focus: External API Integration
Created: October, 2026 (repository created)
Status: Completed
Availability: Live Demo (also runs locally)

## Overview

Weatherly explores how a browser application retrieves and displays data from external APIs. A city search connects two HTTP requests: a geocoding lookup and a current-weather request. The project applies asynchronous JavaScript, JSON parsing, DOM updates, and loading and error handling in a small, practical interface.

## Features

- Search for current weather by city.
- View temperature, weather condition, humidity, wind speed, and feels-like temperature.
- See weather descriptions and icons mapped from WMO weather codes.
- Get loading feedback and error messages for unknown cities or failed requests.
- Use a responsive layout on desktop and mobile.
- Access labeled form controls and live status updates.

## Technologies

- HTML — page structure and accessible form controls.
- CSS — responsive layout, styling, and reduced-motion support.
- Vanilla JavaScript — Fetch API, async/await, and DOM updates.
- Open-Meteo geocoding and weather APIs — city coordinates and current weather.
- HTTP and JSON — requests and response data.
- GitHub Pages — live demo hosting.

## How It Works

1. The user submits a city name.
2. getCoordinates() requests matching locations from Open-Meteo's geocoding API and selects the first result.
3. getCurrentWeather() sends that location's latitude and longitude to the weather API.
4. displayWeather() reads the JSON response, maps the weather code to a description and icon, and updates the page with values and units.
5. Loading feedback disables the search button during the request. Errors hide the weather card and display a message; the button resets when the request finishes.

The app runs entirely in the browser. It requires no backend, API key, or environment variables.

## Project Structure

- index.html — search form, weather card, accessible status messages, and data attribution.
- style.css — visual styling, responsive layout, and reduced-motion support.
- script.js — API requests, weather-code mapping, UI updates, and error handling.
- README.md — project overview and usage instructions.
- .gitignore — Git exclusion rules.

## How to Run

### Live Demo

View Weatherly

Enter a city name and select Search to see its current conditions.

### Run Locally

No build step or package installation is required.

1. Clone the repository:

   git clone https://github.com/kyraofx/weather-app.git
2. Open the project folder:

   cd weather-app
3. Open index.html in your browser.

An internet connection is required to retrieve live weather data from Open-Meteo.

## Testing & Results

Source review confirms that the app implements the request flow, weather rendering, and error-handling paths described above. No automated test suite is included in the repository, and browser behavior has not been re-tested for this documentation update.

Manual checks to run:

| Check | Expected behavior |
|---|---|
| Search for a valid city | Show the matched location, current weather, and units returned by the API. |
| Search for an unknown city | Display a city-not-found message and hide the weather card. |
| Submit an empty search | Prevent a weather request. |
| Search with the network unavailable | Display an error and restore the search button. |
| Search while a request is pending | Show loading feedback and disable the search button. |
| Open at a narrow viewport | Stack the search controls and weather details for smaller screens. |

Known limitations: the app uses only the first geocoding match, so cities with the same name may resolve to an unintended location. It displays current conditions only, with no forecast view, unit selector, or automatic refresh. Live results depend on network access and the external services being available.

———

### About MiniLab

MiniLab is my personal collection of small technical projects created to explore technologies through hands-on learning and experimentation.

Projects are intentionally limited in scope. They may be deployed, run locally, remain experimental, or be unfinished. They are not intended for production use or active maintenance.
