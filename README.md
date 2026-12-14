# Greenergy

An environmental planning dashboard for Maharashtra. It maps air quality district by district and works out how many trees a plantation site needs, weighted by how polluted the local air is.

**Live:** [greenergy-beta.vercel.app](https://greenergy-beta.vercel.app)

![Greenergy dashboard overview](docs/screenshots/overview.webp)

## What it does

- **AQI heatmap.** A Leaflet map of Maharashtra's districts, coloured by live readings from the [World Air Quality Index](https://aqicn.org/api/) API. Switch between AQI, PM2.5, PM10 and NO₂. When the API is unavailable, the map falls back to static district data.
- **Plantation calculator.** Enter a district, soil type, area, population and project length. It returns the number of trees required, the CO₂ absorbed, O₂ generated and PM2.5 removed each year, a yearly maintenance schedule, and species suited to the soil. Tree counts are multiplied by an AQI factor from 1x to 4x, so more polluted districts get more trees.
- **Analytics.** Compare districts on AQI, soil fertility and nitrogen, phosphorus and potassium levels, with filters and charts.
- **Sign-in.** Firebase Authentication. The dashboard, calculator, analytics and heatmap are behind a login.

## Screenshots

| AQI heatmap | Analytics |
| --- | --- |
| ![Heatmap of Maharashtra's districts coloured by AQI](docs/screenshots/aqi.webp) | ![Analytics dashboard comparing districts](docs/screenshots/analytics.webp) |

![Plantation calculator showing 60,000 trees for 50 hectares in Pune](docs/screenshots/calculator.webp)

## Built with

React 18 and Vite, React Router, Tailwind CSS, Recharts for the charts, Leaflet (react-leaflet) for the map, Framer Motion for animation, and Firebase Authentication. Air-quality data comes from the WAQI API.

## Run it locally

```bash
npm install
npm start
```

Vite serves the app at `http://localhost:5173`. The app reads its keys from `.env`:

- `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, `VITE_FIREBASE_APP_ID`: your Firebase project, for sign-in.
- `VITE_WAQI_TOKEN`: a free token from [aqicn.org/data-platform/token](https://aqicn.org/data-platform/token/). Without one, the app uses WAQI's demo token and static data.

`npm run build` creates a production build in `dist/`.

## Team

Built by [CanJayCode](https://github.com/CanJayCode), [PalashKurkute](https://github.com/PalashKurkute) and [shrishpatil24](https://github.com/shrishpatil24).
