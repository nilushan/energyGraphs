# Home Energy Monitoring Dashboard

[![Live demo](https://img.shields.io/badge/live_demo-online-2ea44f)](https://nilushan.github.io/energyGraphs/)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Recharts](https://img.shields.io/badge/Recharts-charts-8884d8)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)

An interactive React dashboard for monitoring and analysing home energy consumption — daily usage, room and device breakdowns, trends, heatmaps, and anomaly detection — through a suite of rich, interactive charts.

### 🔗 [View the live dashboard →](https://nilushan.github.io/energyGraphs/)

<!-- TODO(nilushan): a screenshot or GIF of the dashboard here would make this README far more compelling. -->

## Features

- **Daily Power Consumption** — track daily energy usage patterns
- **Room-wise Analysis** — energy consumption broken down by room
- **Device-level Monitoring** — power consumption for individual devices
- **Weekly Comparisons** — compare usage across different weeks
- **Control Point Analysis** — advanced analysis of energy control points
- **Usage Heatmap** — visualise usage patterns as a heat map
- **Monthly Trends** — track and analyse monthly consumption
- **Anomaly Detection** — surface unusual consumption patterns
- **Device Timeline** — chronological view of device energy usage

## Tech stack

- **React 18** (Create React App) with **React Router** for navigation
- **Recharts** for interactive, composable data visualisations
- **Tailwind CSS** for styling
- **lucide-react** for icons
- Deployed to **GitHub Pages**

## Getting started

**Prerequisites:** Node.js (LTS) and npm.

```bash
npm install
npm start        # http://localhost:3000/energyGraphs
```

### Build & deploy

```bash
npm run build    # production build
npm run deploy   # publish to GitHub Pages (gh-pages)
```

## Project structure

```
src/
  components/    One component per visualisation
                 (DailyPowerConsumption, RoomPowerBreakdown,
                  DevicePowerBreakdown, WeeklyComparisonChart,
                  Heatmap, MonthlyTrends, Timeline, …)
  App.js         Routes + dashboard layout
  index.js       Entry point
```
