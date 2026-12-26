# Phonebook (Full Stack Open - Part 3)

Express and MongoDB backend for the Phonebook application, serving the production build of the Part 2 React frontend.

## Live Application

- Public: https://hsb-devlab.tail0332fe.ts.net/
- Tailscale: http://hsb-devlab.tail0332fe.ts.net:8105

The frontend is served from `/` and the REST API is under `/api/persons`. The `/info` page shows how many people are stored.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env` and set your `MONGODB_URI`.
3. Build the frontend and copy it into this project:
   ```bash
   npm run build:ui
   ```
4. Start the server:
   ```bash
   npm start
   ```
   Or with auto-reload during development:
   ```bash
   npm run dev
   ```

The frontend talks to `/api/persons`. In development, Vite proxies `/api` to `http://localhost:3001`, so `npm run dev` in the frontend still works while the backend is running separately.

## Docker

On the server, MongoDB and the app run as two containers on the `fso-net` network:

- `fso-mongo` (`mongo:7`), data stored in `/opt/fso-part3/mongo-data`
- `fso-part3`, published on port `8105`

The app reads `MONGODB_URI=mongodb://fso-mongo:27017/phonebook` and listens on port `3001` inside the container.

## API Endpoints

- `GET /info` — entry count and server timestamp
- `GET /api/persons` — list all phonebook entries
- `GET /api/persons/:id` — fetch a single entry
- `POST /api/persons` — create a new entry
- `PUT /api/persons/:id` — update an existing entry's number
- `DELETE /api/persons/:id` — delete an entry

Names must be at least 3 characters. Numbers must be at least 8 characters and look like `09-1234556` or `040-123456` (two or three digits, a hyphen, then more digits).

## Linting

```bash
npm run lint
```
