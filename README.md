# PracticalVerse — MVP

A responsive practical technical-learning portal built with React, Vite and Express.

## MVP features
- Responsive landing page and subject catalog
- Searchable programming-language catalog
- Five structured C programming lessons
- Interactive concept experiments (variable, data types, operators, conditions and loops)
- Multiple-choice knowledge checks with explanations
- Learner registration and sign-in (passwords hashed with Node.js scrypt)
- Learner dashboard, lesson completion, bookmarks and quiz-result persistence
- JSON-file persistence for this single-instance prototype

## Requirements
- Node.js 18 or newer
- npm

## Run locally
1. Extract the project.
2. Open a terminal in the project folder.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open the Vite URL printed in the terminal (usually http://localhost:5173).

The Vite development server proxies `/api` to Express on port 4000.

## Production build
Run `npm run build`. The generated frontend is in `dist/`.

## Important production-readiness notes
This is a functional MVP, not yet a hardened production service.
- User records and progress are stored in `server/data/db.json`; use a managed database for production and back it up.
- Session tokens are in-memory and expire when the server restarts. Add durable sessions, expiry, rate limiting, CSRF protections and email verification before public launch.
- Configure HTTPS, secure headers, request logging, backups, monitoring and environment-specific CORS before deployment.
- The interactive code examples are learning visualizations; this MVP does not execute arbitrary user code. A real compiler requires a separate isolated sandbox service.
- No payment/subscription checkout is enabled. Validate student demand and have an eligible adult/business account and payment-provider approval before introducing payments.
- No AI API is connected. Keep any future API keys on the server, never in frontend code.
- The subject and language catalogs describe planned learning areas; the five C lessons are the current authored lesson content.

## Environment
- `PORT` (optional): Express port, defaults to 4000.

## Suggested next release
1. Move persistence to PostgreSQL and add database migrations.
2. Add admin content management and reviewed lesson authoring.
3. Expand learning paths with tested content and practical projects.
4. Add secure code execution through an isolated worker/container service.
5. Add analytics, accessibility review and automated tests.
6. Deploy to a managed host with HTTPS, backups and monitoring.
