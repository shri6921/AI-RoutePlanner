# RouteVedas — Live Traffic & EV SmartRoute AI

An AI-powered electric vehicle route optimization platform built with **React + Vite + TypeScript**, **FastAPI**, **Scikit-learn**, **OSRM / TomTom**, **Leaflet**, and **Recharts**.

## Features
- **Real-Time Live Traffic & Google Maps-Style Autocomplete:** Global location search, turn-by-turn directions, Dark/Light mode, and live traffic layer.
- **ML Model 1 (`RandomForestRegressor`):** Predicts EV energy consumption (kWh) from distance, speed, traffic density, elevation, and temperature.
- **ML Model 2 (`RandomForestRegressor`):** Predicts charging station waiting time (min) from queue length, available ports, hour of day, demand, and charging duration.
- **Visible EV Charging Stations:** Displays OpenChargeMap & corridor charging stations on the map with one-click **Open in Google Maps**.
- **EV vs Petrol Savings & ML Trip Feedback:** Calculates ₹ saved, CO₂ saved (kg), and logs actual trip kWh to SQLite via `/api/trip-feedback`.

## Setup & Run

### 1. Optional API Keys (`backend/.env`)
Copy `backend/.env.example` to `backend/.env` and add free keys (optional—app also runs without keys):
- `TOMTOM_API_KEY`: Enables street-level live traffic flow tiles & live traffic routing delays.
- `OPENCHARGEMAP_API_KEY`: Higher rate limits for OpenChargeMap EV stations.
- `OPENROUTESERVICE_API_KEY`: Real road elevation gain data.

### 2. Backend (FastAPI + Scikit-learn)
```bash
cd backend
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

### 3. Frontend (React + Vite + TypeScript)
```bash
cd frontend
npm.cmd install
npm.cmd run dev
```
