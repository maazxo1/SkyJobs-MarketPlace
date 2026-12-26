# SkyJobs frontend

The React app for [SkyJobs](../README.md), built with Vite and Tailwind.

```bash
npm install
cp .env.example .env    # points at the API on localhost:5000
npm run dev             # http://localhost:5173
npm run build           # writes to dist/
```

Pages are in `src/pages`, one folder per area. API calls are in `src/api`, one file per resource. Colours, spacing and the light and dark themes are set in `src/index.css`.
