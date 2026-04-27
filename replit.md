# Workspace

## Overview

pnpm workspace monorepo containing the Skycast weather forecast app.

## Artifacts

- `artifacts/weather-app` — **Skycast** weather forecast web app (React + Vite, plain JavaScript/JSX, no TypeScript). Uses OpenWeatherMap API. Frontend-only; auth, favorites, and theme are stored in `localStorage`.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **Weather frontend**: React 18 + Vite, plain JavaScript (.jsx) per user request
- **Routing**: wouter
- **Weather API**: OpenWeatherMap (`https://api.openweathermap.org/data/2.5/`)

## Skycast features

- Search by city name or PIN/zip code
- Current weather (temperature, humidity, wind, condition, icon)
- 5-day forecast (date, temp, condition, icon)
- Login / signup / forgot password (frontend-only, localStorage)
- Add/remove favorite cities (per-user, localStorage)
- Light/dark theme toggle (saved preference)
- Geolocation "My Location" button
- Background changes based on weather condition
- Loading spinner and error handling for 404/500/network errors

## Key Commands

- `pnpm --filter @workspace/weather-app run dev` — run weather app locally
- `pnpm --filter @workspace/weather-app run build` — build for production
- `pnpm run typecheck` — full typecheck across all packages

See the `pnpm-workspace` skill for workspace structure.
