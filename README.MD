# Formula 1 API

A minimal REST API built with Node.js and Fastify that exposes Formula 1 data about teams and drivers.

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Fastify
- **Language:** TypeScript
- **Bundler:** tsup

## Getting Started

### Install dependencies

```bash
npm install
```

### Run in development

```bash
npm run start:dev
```

### Run with watch mode

```bash
npm run start:watch
```

### Build and run production

```bash
npm run start:dist
```

The server runs on **port 3333**.

## Endpoints

### `GET /teams`

Returns all F1 teams.

**Response:**
```json
{
  "teams": [
    { "id": 1, "name": "McLaren", "base": "Woking, United Kingdom" },
    ...
  ]
}
```

---

### `GET /drivers`

Returns all registered drivers.

**Response:**
```json
{
  "drivers": [
    { "id": 1, "name": "Max Verstappen", "team": "Red Bull Racing" },
    ...
  ]
}
```

---

### `GET /drivers/:id`

Returns a single driver by ID.

**Response (200):**
```json
{
  "driver": { "id": 1, "name": "Max Verstappen", "team": "Red Bull Racing" }
}
```

**Response (404):**
```json
{
  "message": "Driver Not Found"
}
```
