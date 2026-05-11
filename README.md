Build a production-ready Python FastAPI microservice called **service-registry-api** optimized for deployment on a **single Linux VM** using **PostgreSQL 16** as a local database.

## Goal

Create a centralized configuration registry service for internal applications.

Each application owns a YAML config file in its repo.

During CI/CD build or release:

* Pipeline calls POST API to register/update config.

During application startup:

* App calls GET API to fetch bootstrap config by app name and environment.

Design for fast MVP delivery, reliability, and easy future scaling.

---

# Deployment Target

Single VM (Ubuntu 24.04 LTS preferred)

Run all components locally:

* FastAPI service
* PostgreSQL 16
* Redis
* Nginx reverse proxy

Use Docker Compose.

---

# Tech Stack

Use:

* Python 3.12
* FastAPI
* Uvicorn
* SQLAlchemy 2.0
* PostgreSQL 16
* Pydantic v2
* Alembic
* Redis
* PyYAML
* structlog (or standard JSON logging)
* Docker / Docker Compose
* pytest

---

# Project Structure

service-registry-api/

app/

* main.py
* config.py
* database.py
* models.py
* schemas.py
* crud.py
* cache.py
* auth.py
* validators.py
* middleware.py

app/routes/

* register.py
* bootstrap.py
* health.py

tests/

Dockerfile
docker-compose.yml
nginx.conf
requirements.txt
.env.example
README.md

---

# Core APIs

## 1. Register API

POST /api/v1/register

Purpose:
Applications self-enroll and publish config during build/release.

Support:

* application/json
* text/yaml
* text/x-yaml

### Example Request JSON

{
"application": {
"name": "checkout-service",
"owner": "commerce-team",
"version": "1.3.2"
},
"environment": {
"dev": {
"host": "checkout-dev.local",
"port": 8080
},
"pat": {
"host": "checkout-pat.local",
"port": 8080
},
"prod": {
"host": "checkout.company.com",
"port": 80
}
},
"params": {
"timeoutMs": 3000,
"retryCount": 2,
"featureCheckoutV2": true
},
"dependencies": [
"auth-service",
"payment-service"
]
}

### Response

{
"status": "success",
"message": "Config registered",
"appName": "checkout-service",
"revision": 7
}

### Behavior

* Validate schema
* Create application if new
* Save immutable config revision
* Auto increment revision number
* Invalidate Redis cache keys for app
* Return latest revision

---

## 2. Bootstrap API

GET /api/v1/bootstrap/{app_name}/{env}

Example:

GET /api/v1/bootstrap/checkout-service/prod

### Response

{
"appName": "checkout-service",
"env": "prod",
"revision": 7,
"host": "checkout.company.com",
"port": 80,
"owner": "commerce-team",
"version": "1.3.2",
"params": {
"timeoutMs": 3000,
"retryCount": 2
},
"dependencies": [
"auth-service",
"payment-service"
]
}

### Behavior

* Check Redis first
* If hit, return cached payload
* If miss, query latest config revision
* Cache response for 300 seconds
* Return JSON

---

## 3. Health API

GET /health

Response:

{
"status": "ok"
}

Also create:

GET /ready

Checks:

* PostgreSQL connectivity
* Redis connectivity

---

# Database Design (PostgreSQL 16)

## applications table

id SERIAL PRIMARY KEY
name VARCHAR UNIQUE NOT NULL
owner VARCHAR NOT NULL
created_at TIMESTAMP
updated_at TIMESTAMP

## config_revisions table

id BIGSERIAL PRIMARY KEY
application_id INT REFERENCES applications(id)
revision_number INT NOT NULL
version VARCHAR NOT NULL
config_json JSONB NOT NULL
created_at TIMESTAMP DEFAULT now()

## Indexes

* UNIQUE(application_id, revision_number)
* INDEX(application_id, created_at DESC)
* GIN(config_json)

---

# Validation Rules

Reject if:

* application.name missing
* owner missing
* version missing
* no environments
* host empty
* port invalid
* duplicate dependencies
* invalid env names

Allowed env names:

dev, pat, qa, stage, prod

Return clean 400 responses.

---

# Security

Use API key auth.

Header:

x-api-key: SECRET_KEY

Rules:

* POST requires API key
* GET open for internal network
* health open

Read key from .env

---

# Redis Cache

Use keys:

bootstrap:{app}:{env}

TTL:

300 seconds

Invalidate all env keys on POST.

---

# Logging

Use JSON structured logs.

Log:

* request_id
* method
* path
* latency_ms
* cache_hit/cache_miss
* register events
* errors

---

# Middleware

Implement:

* request ID middleware
* timing middleware
* exception handler
* CORS disabled by default

---

# Docker Compose

Create services:

## api

Build local Dockerfile
Expose 8000

## postgres

image: postgres:16
Persistent volume

## redis

image: redis:7

## nginx

Reverse proxy on port 80 to api:8000

---

# Nginx Config

* reverse proxy to FastAPI
* gzip enabled
* request timeout 30s
* basic security headers

---

# Persistence

Use named Docker volumes:

* postgres_data
* redis_data

---

# Alembic

Provide migrations and startup commands.

---

# Tests (pytest)

Write tests:

1. register success
2. register invalid payload
3. unauthorized register
4. bootstrap success
5. bootstrap cached response
6. bootstrap not found
7. health success

---

# README.md Must Include

## Local Run

docker-compose up --build

## URLs

* http://localhost/health
* http://localhost/docs
* http://localhost/api/v1/register
* http://localhost/api/v1/bootstrap/checkout-service/prod

## Example curl Register

curl -X POST http://localhost/api/v1/register 
-H "x-api-key: changeme" 
-H "Content-Type: application/json" 
-d '{...}'

## Backup Commands

pg_dump example

## Upgrade Notes

How to move PostgreSQL to remote DB later.

---

# Code Quality

* fully typed Python
* async routes
* SQLAlchemy modern style
* clean separation layers
* reusable services
* production-grade error handling
* no placeholder code

---

# Bonus Features

If time permits:

* Swagger tags
* YAML file upload endpoint
* config diff endpoint
* rate limiting skeleton
* revision rollback endpoint

---

# Deliverables

Return full runnable source code file-by-file.

Must run immediately with:

docker-compose up --build

No pseudo code.

