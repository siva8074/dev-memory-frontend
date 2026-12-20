# DevMemory Frontend

React + Vite UI for DevMemory.

Backend: [dev-memory-backend](https://github.com/YOUR_USERNAME/dev-memory-backend)

## Run locally

1. Start the backend first (see the backend README), so the API is on http://localhost:8000.
2. `cp .env.example .env`  (sets `VITE_API_URL` to the backend address)
3. `npm install`
4. `npm run dev`
5. Open http://localhost:5173

## Build

```
npm run build
```

Output goes to `dist/`. Set `VITE_API_URL` at build time to point the UI at a deployed API.
