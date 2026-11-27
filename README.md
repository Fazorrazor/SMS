# SMS - Stock Management System

Stock Management System built with React, TypeScript, Vite, and Node.js for real-time inventory tracking and point-of-sale operations.

## Features

- **Inventory Management:** Real-time tracking of products, SKUs, and stock levels.
- **Sales Tracking:** Point-of-sale workflow supporting Cash, Card, and Transfer payment methods.
- **Reports and Analytics:** Daily summaries, revenue tracking, and inventory valuation charts.
- **User Management:** Role-based access control for Admin and Staff accounts.
- **Theme Support:** Dark and light mode interface.
- **Real-Time Sync:** Socket.io event updates across connected devices.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, Framer Motion, Recharts
- **Backend:** Node.js, Express, Socket.io
- **Database:** PostgreSQL (production) / SQLite (local development)
- **Deployment:** GitHub Pages (frontend) and Render (backend)

## Deployment

### Frontend (GitHub Pages)

The frontend deploys via GitHub Actions on pushes to `main`.

- **SPA Support:** Uses a `404.html` fallback so `BrowserRouter` routes resolve on page refresh.
- **Config:** Ensure `base: '/SMS/'` in `vite.config.ts` matches the repository name.

### Backend (Render)

Includes a `render.yaml` Blueprint for Render deployment:

1. Connect the repository to Render.
2. Render provisions the Node.js web service and managed PostgreSQL database from the Blueprint.
3. Update `src/config.ts` with the deployed backend URL.

## Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/Fazorrazor/SMS.git
   cd SMS
   ```

2. Start the backend:
   ```bash
   cd server
   npm install
   # Create a .env file with DATABASE_URL
   npm run dev
   ```

3. Start the frontend:
   ```bash
   cd ..
   npm install
   npm run dev
   ```

## License

MIT
