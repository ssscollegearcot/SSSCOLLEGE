# SSS College of Arts, Science & Management — Arcot

Official website for SSS College of Arts, Science & Management, Arcot, affiliated to Thiruvalluvar University.

## Project structure

- `index.html` — website shell and page content
- `style.css` — design system, component styling and responsive layouts
- `script.js` — navigation, page interactions and API integration
- `images/`, `videos/` — college identity and media assets
- `backend/` — Express API and JSON-backed college data
- `notes-site/` — supporting notes/resources site

## Requirements

- Node.js 18 or newer
- npm
- A modern browser

## Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/ssscollegearcot/SSSCOLLEGE.git
   cd SSSCOLLEGE
   ```
2. Install backend dependencies and start the API:
   ```bash
   cd backend
   npm install
   npm start
   ```
3. Open [http://localhost:3001](http://localhost:3001). The Express server serves the project root and API from the same origin.

For local development with automatic server restarts, run `npm install` and `npm run dev` in `backend/`.

## API

The backend listens on `PORT` (default `3001`) and exposes:

- `GET /api/health`
- `GET /api/announcements`
- `GET /api/departments`
- `GET /api/qpapers`
- `GET /api/placements`

The frontend uses `http://localhost:3001/api` locally and the same-origin `/api` path in production. If the frontend and API are deployed separately, configure your hosting provider to proxy `/api` to the backend service.

## Deployment

Deploy the static website and Express API together where possible. Set the backend's `PORT` environment variable to the port supplied by your host. If deploying separately, configure a reverse proxy for `/api` and enable only the required CORS origins in the backend before production.

Keep the original college logo, photographs and other approved institutional assets in the existing `images/` and `videos/` directories. Review announcement dates and admissions details before each academic-year update.

## Accessibility and responsive behavior

The stylesheet includes responsive layouts for phone, tablet and desktop widths, visible keyboard focus styles and reduced-motion support. The mobile navigation closes when a link is selected, Escape is pressed, or the viewport returns to desktop width.

## Important production note

The backend currently contains sample student/staff login records intended for demonstration. Do not use those credentials or the sample authentication flow for real student records. Replace it with secure authentication, hashed passwords and a persistent database before enabling a live portal.
