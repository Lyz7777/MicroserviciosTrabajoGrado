# Thesis Management System: Microservices 🎓

University project for managing undergraduate theses (*trabajos de grado*): submission of proposal forms ("Formato A"), review, notifications and progress tracking, built as independent Spring Boot microservices.

> 🇪🇸 [Versión en español](README.es.md)

> Team project (Universidad del Cauca, 2025). **My contribution:** the **Submission service** and its integration with **Progress Tracking** (see below).

## Architecture

```
                ┌──────────────┐
  client ─────► │ API Gateway  │  JWT validation, routing (:8080)
                └──────┬───────┘
      ┌────────────────┼──────────────────┬────────────────────┐
      ▼                ▼                  ▼                    ▼
 Identity (:8081)  Submission (:8082)  Notification (:8083)  Progress Tracking
  users + JWT       Formato A,           email / mock         read model of
                    anteproyecto         notifications        thesis status
      │                │  ▲                  ▲                    ▲
      ▼                ▼  │ domain events    │                    │
  PostgreSQL       PostgreSQL ──────────► RabbitMQ ───────────────┘
```

- One **PostgreSQL** database per service (database-per-service)
- **RabbitMQ** for asynchronous, event-driven communication
- **JWT** issued by Identity and validated at the Gateway

## What I built

- **Submission service:** models the proposal lifecycle with the **State pattern** (Formato A filled in → presented to coordinator → under committee evaluation → accepted, rejected or corrections requested), including Formato A re-submissions and the step to *anteproyecto*.
- **Domain events:** Submission publishes events to RabbitMQ; **Progress Tracking** consumes them to keep an up-to-date read model (**event-driven CQRS**).
- **Notifications:** triggered on submission and resubmission of Formato A.
- **DevOps fixes:** solved Docker networking and Maven build issues so the stack starts with one command.

## Tech stack

Java 21 · Spring Boot 3 · Spring Cloud Gateway · Spring Data JPA · PostgreSQL · RabbitMQ · JWT · Docker Compose · Maven

## Getting started

**Prerequisites:** Docker Desktop (4 GB RAM free); ports 8080–8083, 5432–5434, 5672 and 15672 free.

```bash
cp .env.example .env      # fill in your own values: never commit .env
docker compose up -d
docker compose ps
```

RabbitMQ management UI: http://localhost:15672

## Project structure

```
gateway-service/
identity-service/
submission-service/
notification-service/
progress-tracking-service/
review-service/
docker-compose.yml
.env.example
```

## Team

[@FaberGG](https://github.com/FaberGG) · [@Lyz7777](https://github.com/Lyz7777) · [@SofiaMorenoT](https://github.com/SofiaMorenoT) · [@Nes-07](https://github.com/Nes-07) · [@henersson](https://github.com/henersson)
