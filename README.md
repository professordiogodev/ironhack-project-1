<!-- © 2024 | Ironhack -->

---

# Multi-Stack Voting Application (Example Voting App)

**A distributed practice app for DevOps.** People vote between two options on a web page, and a second page shows the totals live. It is made of **five services written in three languages**, and each one has to find the others over the network. This copy of the [Docker Example Voting App](https://github.com/dockersamples/example-voting-app) has a few fixes (see [What is different](#what-is-different-from-the-original)) and is the code used in the Ironhack DevOps bootcamp **Project 1**, where the five services run on three AWS servers.

## The five services

| Service | Language | What it does | Port |
|---------|----------|--------------|------|
| `vote` (folder `vote/`) | Python (Flask, gunicorn) | The page where people vote. Pushes every vote to Redis | 80, or `PORT` |
| Redis | | A queue that holds the votes until the worker takes them | 6379 |
| `worker` (folder `worker/`) | .NET 10 | Takes votes from Redis and writes them to PostgreSQL. It calls out, nobody calls it | none |
| PostgreSQL | | The database that stores the votes for good | 5432 |
| `result` (folder `result/`) | Node.js (Express, socket.io) | Reads PostgreSQL every second and shows the totals live | 4000, or `PORT` |

One vote travels: browser, `vote`, Redis, `worker`, PostgreSQL, `result`, browser.

![The five services: a user reaches vote and result; vote writes to redis; the worker reads redis and writes to db; result reads db](https://raw.githubusercontent.com/dockersamples/example-voting-app/main/architecture.excalidraw.png)

*The five services and who talks to whom (picture from the original Docker project).*

## The same app on three AWS servers (bootcamp Project 1)

In the bootcamp the services are grouped by what they need, not one machine per service, and every machine may talk only to the machines that need it:

| Machine | Runs | Why together |
|---------|------|--------------|
| `web-server` (public subnet) | `vote` (port 80) and `result` (port 8080) | Two small web apps with no state, both facing the internet |
| `worker-server` (private subnet) | the `worker` | It only calls out; it needs no open port |
| `data-server` (private subnet) | Redis (6379) and PostgreSQL (5432) | Both keep the data, both must stay private |

![Network map: internet users reach vote on port 80 and result on port 8080 on the web-server; vote uses redis on port 6379 and result uses postgres on port 5432 on the db-server; the worker-server uses redis and postgres](https://raw.githubusercontent.com/professordiogodev/devops-bootcamp-charts/main/chart-project-1-network.png)

There are no containers in Project 1: each service is started by a systemd unit. Docker comes in the next block of the course, so the Docker instructions further down are for reference.

## What is different from the original

- Every host, port and credential is read from an environment variable, so the services can run on different machines (see the table below).
- The worker runs on the .NET 10 SDK, `result` on Node.js and `vote` on Python 3, all available from the Ubuntu 24.04 package sources.
- `vote` serves its static files under `/vote`, so it also works behind a reverse proxy that routes only that path.

---

## How to run each component (no Docker)

Start the data first, then the three apps, and tell each app where its neighbours are with environment variables. The defaults (`redis`, `db`, `postgres`/`postgres`) only suit Docker Compose, where those names exist.

| Variable | Read by | Default | Meaning |
|----------|---------|---------|---------|
| `REDIS_HOST`, `REDIS_PORT` | `vote`, `worker` (host only) | `redis`, `6379` | Where Redis is |
| `DB_HOST`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME` | `worker` | `db`, `postgres`, `postgres`, `postgres` | How the worker reaches PostgreSQL |
| `PG_HOST`, `PG_PORT`, `PG_USER`, `PG_PASSWORD`, `PG_DATABASE` | `result` | `db`, `5432`, `postgres`, `postgres`, `postgres` | How `result` reaches PostgreSQL |
| `PORT` | `vote`, `result` | `80`, `4000` | The port the web app listens on |
| `OPTION_A`, `OPTION_B`, `VOTING_MODE` | `vote` (`VOTING_MODE` also the worker) | `Cats`, `Dogs`, `every-click` | The two options, and `every-click` or `one-per-voter` |

Never write a real password in a file you commit. Pass it through the environment.

### Redis

Install Redis ([https://redis.io/docs/getting-started/](https://redis.io/docs/getting-started/)) and start it with `redis-server`. It listens on port 6379.

### PostgreSQL

Install PostgreSQL ([https://www.postgresql.org/download/](https://www.postgresql.org/download/)) and start it. Note the user and password you set (the defaults the apps expect are `postgres`/`postgres`). It listens on port 5432.

### Worker (.NET)

Install the .NET 10 SDK, then:

```bash
cd worker
dotnet restore
REDIS_HOST=localhost DB_HOST=localhost dotnet run
```

The worker connects to Redis and PostgreSQL and waits for votes.

### Vote (Python)

Python 3 with `pip`:

```bash
cd vote
pip install -r requirements.txt
REDIS_HOST=localhost PORT=8000 python app.py
```

Open [http://localhost:8000](http://localhost:8000). On Linux, ports below 1024 (such as the default 80) normally need root.

### Result (Node.js)

Node.js with `npm`:

```bash
cd result
npm install
PG_HOST=localhost node server.js
```

Open [http://localhost:4000](http://localhost:4000).

**Check the whole path:** vote on the `vote` page, and the total on the `result` page must change within a few seconds. If it does not, look at the worker's output first: it says which host it could not reach.

---

## Running the Entire Stack in Docker

### Building and Running Individual Services

You can build each service with Docker and run them individually:

- **Vote (Python)**:
  ```bash
  docker build -t myorg/vote:latest ./vote
  docker run --name vote -p 8080:80 myorg/vote:latest
  ```
  Visit [http://localhost:8080](http://localhost:8080).

- **Redis** (official image, no build needed):
  ```bash
  docker run --name redis -p 6379:6379 redis:alpine
  ```

- **Worker (.NET)**:
  ```bash
  docker build -t myorg/worker:latest ./worker
  docker run --name worker myorg/worker:latest
  ```
  
- **Postgres**:
  ```bash
  docker run --name db -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres:18-alpine
  ```

- **Result (Node.js)**:
  ```bash
  docker build -t myorg/result:latest ./result
  docker run --name result -p 8081:80 myorg/result:latest
  ```
  Visit [http://localhost:8081](http://localhost:8081).

### Using Docker Compose

Before the first start, create a file named `.env` next to `docker-compose.yml` with one line, `DB_PASSWORD=` followed by a password of your choice (letters and digits only). Save it as plain text with exactly that name. Do not commit this file. Compose will not start without it, and to change the password later run `docker compose down -v` first.

The easiest way to run the entire stack is via Docker Compose. From the project root directory:

```bash
docker compose up
```

This will:

- Pull the prebuilt `pokfinner/vote`, `pokfinner/result` and `pokfinner/worker` images and run them. To run your own code instead, uncomment the `build:` lines in `docker-compose.yml`, indent them to line up with `image:`, and start with `docker compose up --build`.
- Run Redis and Postgres from their official images.
- Set up networks, volumes, and environment variables so all services can communicate.

Visit [http://localhost:8080](http://localhost:8080) to vote and [http://localhost:8081](http://localhost:8081) to see results.

---

## Notes on Platforms (arm64 vs amd64)

If you’re on an arm64 machine (e.g., Apple Silicon M1/M2) and encounter issues with images or dependencies that assume amd64, you can use Docker `buildx`:

```bash
docker buildx build --platform linux/amd64 -t myorg/worker:latest ./worker
```

This ensures the image is built for the desired platform.

---
