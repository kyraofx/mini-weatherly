# Weatherly

A responsive weather application that retrieves and displays current weather conditions for cities around the world using the Open-Meteo API.

*Part of [MiniLab](https://github.com/kyraofx/mini-lab) — a collection of hands-on technical learning projects.*

**Category:** APIs & Integrations  
**Learning Focus:** External API Integration  
**Created:** October 2026  
**Status:** Completed  
**Availability:** Live Demo

## Overview

Weatherly was created to explore how web applications communicate with external APIs, retrieve JSON data, and dynamically display information.

Users can search for a city and view its current weather conditions through a responsive browser interface.

## Features

- City-based weather search
- Current temperature and feels-like temperature
- Weather conditions and icons
- Humidity and wind speed
- Geocoding and weather API integration
- Loading states and error handling
- Responsive desktop and mobile interface

## Technologies

- HTML
- CSS
- Vanilla JavaScript
- Open-Meteo API
- Fetch API
- HTTP and JSON
- GitHub Pages

## How It Works

1. The user enters a city name.
2. The Open-Meteo geocoding API retrieves the city's latitude and longitude.
3. The weather API retrieves current conditions using those coordinates.
4. JavaScript parses the JSON response.
5. Weather information is dynamically displayed on the interface.
6. Loading states and error messages handle pending or unsuccessful requests.

## Project Structure

- `index.html` — Application structure and user interface
- `style.css` — Styling and responsive layout
- `script.js` — API integration, data processing, and interface updates
- `.gitignore` — Git exclusion rules
- `README.md` — Project documentation

## How to Run

### Live Demo

[Try Weatherly](https://kyraofx.github.io/weather-app/)

### Run Locally

Clone the repository:

```bash
git clone https://github.com/kyraofx/weather-app.git
cd weather-app
```

Open `index.html` in a browser.

No API key, backend, package installation, or build step is required. An internet connection is required to retrieve weather data.

## Limitations

- Displays current weather conditions only.
- Uses the first matching location returned by the geocoding API.
- Depends on external API availability.
- No automated test suite is included.

---

### About MiniLab

MiniLab is my personal collection of small technical projects created to explore technologies through hands-on learning and experimentation.

Projects are intentionally limited in scope. They may be deployed, run locally, remain experimental, or be unfinished. They are not intended for production use or active maintenance.
