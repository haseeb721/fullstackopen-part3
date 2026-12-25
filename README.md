# Phonebook Backend (Full Stack Open - Part 3)

Express and MongoDB backend for the Phonebook application.

## Live Application

- URL: _Pending deployment (Render / Fly.io)_

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env` and set your `MONGODB_URI`.
3. Start the server:
   ```bash
   npm start
   ```
   Or with auto-reload during development:
   ```bash
   npm run dev
   ```

## API Endpoints

- `GET /info` — entry count and server timestamp
- `GET /api/persons` — list all phonebook entries
- `GET /api/persons/:id` — fetch a single entry
- `POST /api/persons` — create a new entry
- `PUT /api/persons/:id` — update an existing entry's number
- `DELETE /api/persons/:id` — delete an entry

## Linting

```bash
npm run lint
```
