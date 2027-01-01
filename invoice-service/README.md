# invoice-service

**Invoice Generation Microservice**

---

## Overview

The `invoice-service` generates invoices for completed bookings/payments. It owns its own PostgreSQL database and registers with Eureka, fetching configuration from the Config Server.

---

## Key Facts

| Item | Value |
|------|-------|
| Group / Artifact | `com.airline` / `invoice-service` |
| Version | `0.0.1-SNAPSHOT` |
| Java | 17 |
| Spring Boot | 3.2.6 |
| Spring Cloud | 2023.0.2 |
| Port | `8094` |
| Database | PostgreSQL |
| Docker image | `hunayhub97/invoice-server` |
| Container name | `invoice` |

---

## Responsibilities

- Generate invoices
- Store invoice records in PostgreSQL
- Service discovery via Eureka
- Externalized configuration via Spring Cloud Config

---

## Database

- PostgreSQL (runtime driver)
- Hibernate DDL: `update`
- Dialect: `PostgreSQLDialect`

---

## REST Endpoints

Base path: `/invoice` (also reachable via Gateway at `/invoice/**`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/invoice/...` | Create invoice |
| `GET` | `/invoice/...` | Retrieve invoices |

*(Consult the InvoiceController for exact mappings.)*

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

Container: `invoice`, ports `8094:8094`, depends on `service-reg` and `postgres`.

---
