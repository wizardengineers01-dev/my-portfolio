HH-portfolio
=============

This repository contains a single Express backend that serves a static front-end from the `public/` folder.

Quick start (locally):

1. Copy `.env.example` to `.env` and set your credentials (MAIL_USER, MAIL_PASS, MAIL_RECEIVER, PORT).
2. Install dependencies: `npm install`
3. Start locally: `npm run dev` (requires `nodemon`) or `npm start`.
4. Backend routes: POST `/api/contact` expects `{ name, email, message }` JSON.

Deployment notes (Render/Heroku):

- Do NOT commit your `.env` file. Use the host's environment settings to set MAIL_* and PORT.
- Add `Procfile` (already present) with `web: node server.js` for Heroku/Render.

If you want, I can:
- Prepare a zip of these backend files so you can upload them via GitHub web, or
- Walk you through the GitHub web UI steps to add these files to the repo (recommended for one-off updates).
