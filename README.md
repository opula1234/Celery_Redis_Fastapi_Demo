# Celery, Redis & FastAPI Demo

A FastAPI application that queues asynchronous report-generation tasks with **Celery**, stores task results in **Redis**, monitors workers with **Flower**, and outputs structured daily logs.

## Tech Stack

- **API Framework:** FastAPI
- **Task Queue:** Celery
- **Message Broker & Result Backend:** Redis
- **Task Monitoring:** Flower
- **Containerization:** Docker & Docker Compose

## Project Structure

```text
.
├── src/
│   └── celery_demo/
│       ├── main.py            # FastAPI routes and endpoints
│       ├── tasks.py           # Celery app and background tasks
│       └── logging_config.py  # Structured console & daily file logging
├── logs/                      # Auto-generated daily log folders (gitignored)
├── docker-compose.yml
└── README.md
