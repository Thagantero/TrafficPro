# TrafficPro

A full-stack web traffic simulation prototype with a separate React client and Express API. The interface includes user accounts, a dashboard, a trial flow, pricing and traffic simulation controls.

## Architecture

- `frontend/` — Create React App application with React Router, authentication context, dashboard and simulation form.
- `backend/` — Node.js and Express server, MongoDB/Mongoose persistence, JWT authentication and traffic records.
- `backend/routes/` and `backend/services/` — server routes and simulation-related service code.

## Development

Each directory has its own `package.json`. Install dependencies separately with `npm ci`. The frontend exposes `npm start`, `npm run build` and `npm test`; the backend exposes `npm run dev` and `npm start`. Configure a local MongoDB connection using `MONGO_URI` and keep authentication secrets private.

## Intended use and limitations

Restrict any traffic testing to controlled environments and systems you own or have explicit permission to test. Do not use synthetic traffic to manipulate advertising, visitor statistics or third-party services. Review authentication, input validation, rate limits and authorization before any deployment.
