# TinkerStore Deployment

Deployment configuration for the TinkerStore application.

This repository contains the Docker Compose configuration, Nginx reverse proxy, and infrastructure required to run the application in a production-like environment.

The application source code is maintained in separate repositories.

## Related Repositories

| Repository   | Description                 |
| ------------ | --------------------------- |
| **Frontend** | [https://github.com/SanketJawali/tinker-store-frontend](https://github.com/SanketJawali/tinker-store-frontend) |
| **API**      | [https://github.com/SanketJawali/tinker-store-api](https://github.com/SanketJawali/tinker-store-api)      |

---

## Architecture

```text
                        Internet
                            │
                            ▼
                     Nginx (Port 80)
                            │
            ┌───────────────┴───────────────┐
            ▼                               ▼
      Static SolidJS SPA             FastAPI Backend
                                             │
                                   ┌─────────┴─────────┐
                                   ▼                   ▼
                                Redis               Turso
                              (Container)      (Managed DB)
```

### Services

| Service   | Purpose                                                                                   |
| --------- | ----------------------------------------------------------------------------------------- |
| **proxy** | Nginx reverse proxy serving the frontend and forwarding `/api/*` requests to the backend. |
| **api**   | FastAPI application providing the REST API.                                               |
| **redis** | Redis cache for carts, sessions, and application caching.                                 |
| **turso** | Managed SQLite-compatible database (external service).                                    |

---

## Request Flow

```
Browser
    │
    ▼
Nginx
 ├── /          → Static frontend
 └── /api/*     → FastAPI
                      │
                      ├── Redis
                      └── Turso
```

Only the Nginx service is publicly exposed.

Redis and the API communicate exclusively over Docker's internal network.

---

## Repository Structure

```text
.
├── docker-compose.yml
├── nginx/
│   ├── Dockerfile
│   └── nginx.conf
└── README.md
```

---

## Running Locally

### Prerequisites

* Docker
* Docker Compose

### Start

```bash
docker compose up --build
```

The application will be available at:

```
http://localhost
```

---

## Networking

Docker Compose automatically creates a private network.

Internal service names:

| Service | Hostname |
| ------- | -------- |
| Nginx   | `proxy`  |
| API     | `api`    |
| Redis   | `redis`  |

The backend connects to Redis using:

```
redis://redis:6379
```

The frontend communicates with the backend using relative requests:

```
/api/...
```

Nginx forwards these requests to the API container.

---

## Production Notes

* Multi-stage Docker builds are used to produce small runtime images.
* The frontend is served as static assets by Nginx.
* FastAPI is accessible only through the reverse proxy.
* Redis is private to the Docker network.
* Turso is managed externally and is not containerized.

---

## Deployment

This repository is intended to be deployed using Docker Compose.

A future CI/CD pipeline will:

1. Build application images.
2. Push images to a container registry.
3. Pull updated images on the target server.
4. Restart the services with Docker Compose.

---

## License
MIT License
