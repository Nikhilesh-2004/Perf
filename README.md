# Next.js Performance Dashboard (App Router + TypeScript)

Real-time 60fps charts without any chart library. Canvas-based rendering + React concurrency.

## Setup
```bash
npm install
npm run dev
```

## Production
```bash
npm run build
npm start
```

## Features
- Canvas rendering for line, bar, scatter, heatmap
- Real-time simulated stream (100ms)
- Virtualized data table
- FPS & Memory monitor
- Time range & category filtering
- App Router (server component for initial data; client for live interactivity)

## Performance Testing
Open the dashboard and enable Chrome Performance panel. Observe FPS counter in the UI.

## Notes
- No D3/Chart.js used
- Minimal dependencies
