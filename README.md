# Raspberry PI Lux Sensor API

This repository contains a Fastify API server that reads lux values from a light sensor connected to a Raspberry PI.

## Prerequisites

- Raspberry PI (Tested with 4 Model B)
- Light sensor module [cqrobot wiki TSL2491X_Light_Sensor](http://www.cqrobot.wiki/index.php/TSL2591X_Light_Sensor)
- Node.js and npm installed on the Raspberry pi

## Installation

1. Clone this repo to your Raspberry PI:

```bash
git clone https://github.com/DeTonti-Bunker/lux-api.git
```

2. Install dependencies:

```bash
npm ci
```

3. Start the server:

```bash
npm run start
```

4. Test the API (returns the current lux value from the light sensor):

```bash
curl http://localhost:3000/lux
```

```json
{
  "lux": 11
}
```

## Database (SQLite in Docker)

The API stores data in a SQLite file at `db/lux.db`. SQLite has no server process. The Docker container provides the `sqlite3` CLI and mounts `./db` at `/db`, so the API, the seed script and the container all share the same file.

Requires Docker with Docker Compose.

1. Start the container (this also creates the `db/` directory):

```bash
docker compose up -d --build
```

2. Create the tables and insert default values:

```bash
npm run seed
```

3. Open a SQLite shell on the database:

```bash
docker compose exec sqlite sqlite3 /db/lux.db
```

Or run a single query:

```bash
docker compose exec sqlite sqlite3 /db/lux.db "select * from lux;"
```

4. Stop the container (the data stays in `db/lux.db`):

```bash
docker compose down
```

The configuration is in `docker-compose.yml` and `docker/sqlite/Dockerfile`.

## API Endpoints

- `GET /lux`: Returns the current lux value from the light sensor

```json
{
  "lux": 11
}
```

- `GET /lux/max`: Returns the maximum lux value possible.

```json
{
  "lux": 188
}
```

- `GET /lux/min`: Returns the minimum lux value possible.

```json
{
  "lux": 0
}
```

## Hardware Setup

![Sensor Wiring](./images/TSL25911-73.png)
![GPIO Diagram](./images/GPIO-Pinout-Diagram-2.png)

Refer to the instructions (but make sure to connect the VCC to the 3.3V PIN):

- Light sensor module [cqrobot wiki TSL2491X_Light_Sensor](http://www.cqrobot.wiki/index.php/TSL2591X_Light_Sensor)
