# payment-service

**Payment Processing Microservice**

---

## Overview

The `payment-service` handles payment processing for bookings. It receives payment events asynchronously from `booking-service` via **RabbitMQ** (Spring AMQP). It owns its own PostgreSQL database.

---

## Key Facts

| Item | Value |
|------|-------|
| Group / Artifact | `com.airline` / `payment-service` |
| Version | `0.0.1-SNAPSHOT` |
| Java | 17 |
| Spring Boot | 3.2.6 |
| Spring Cloud | 2023.0.2 |
| Port | `8093` |
| Database | PostgreSQL |
| Docker image | `hunayhub97/payment-server` |
| Container name | `payment` |

---

## Responsibilities

- Process payments for bookings
- Consume payment events from RabbitMQ (published by `booking-service`)
- Store payment records in PostgreSQL
- Register with Eureka and fetch config from Config Server

---

## Async Messaging (RabbitMQ / Spring AMQP)

- Dependency: `spring-boot-starter-amqp`
- Receives `PaymentDTO` messages sent by `booking-service`'s `PaymentMessageProducer`.

---

## Database

- PostgreSQL (runtime driver)
- Hibernate DDL: `update`
- Dialect: `PostgreSQLDialect`

---

## REST Endpoints

Base path: `/payment` (also reachable via Gateway at `/payment/**`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/payment/...` | Process payment |
| `GET` | `/payment/...` | Retrieve payment records |

*(Consult the PaymentController for exact mappings.)*

---

## Configuration Profiles

| Profile | File | Notes |
|---------|------|-------|
| default | `application.properties` | Local dev |
| docker | `application-docker.properties` | Container hostnames |
| k8s | `application-k8s.properties` | Kubernetes |

---

## Dependencies (notable)

- `spring-boot-starter-data-jpa`
- `spring-boot-starter-validation`
- `spring-boot-starter-web`
- `spring-boot-starter-actuator`
- `spring-boot-starter-amqp` (RabbitMQ)
- `spring-cloud-starter-netflix-eureka-client`
- `spring-cloud-starter-openfeign`
- `spring-cloud-starter-config`
- `modelmapper`
- `postgresql` (runtime)
- Tracing: Brave, Zipkin, Micrometer, Feign Micrometer

---

## Build & Run

```bash
# Build
./mvnw clean package -DskipTests

# Run locally
./mvnw spring-boot:run

# Docker Compose (orchestration lives in customer-service/)
cd ../customer-service
docker-compose up --build
```

Container: `payment`, ports `8093:8093`, depends on `service-reg` and `postgres`.

---
