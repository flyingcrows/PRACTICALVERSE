# Deployment checklist

The app is prepared for a single-service Node host such as Render.

1. Put this project in a Git repository you control.
2. Create a new Web Service from that repository in your hosting account.
3. Use build command `npm install && npm run build` and start command `npm start`.
4. Set `PORT` if your host does not inject it. The server serves the built Vite frontend and `/api` from one origin.
5. Verify `/api/health`, register a test learner, open a lesson, submit a quiz, bookmark it and confirm the dashboard updates.
6. Before inviting real users, move JSON persistence to managed PostgreSQL and configure durable sessions, HTTPS, backups, rate limiting, logging and monitoring.

`render.yaml` provides a starter Render blueprint. Hosting provider account access and deployment approval are required to publish a live URL; this source package does not deploy itself.