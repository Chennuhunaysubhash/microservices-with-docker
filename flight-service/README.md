# flight-service

**Flight Scheduling & Management Microservice**

---

## Overview

The `flight-service` manages flight schedules: create, update, search, and retrieve flight details. It is called by `customer-service` and `booking-service` via OpenFeign.

It owns its own PostgreSQL database and uses Spring Cloud Config + Eureka for externalized configuration and service discovery.

---

## Key Facts

| Item | Value |
|------|-------|
| Group / Artifact | `com.airline` / `flight-service` |
| Version | `0.0.1-SNAPSHOT` |
| Java | 17 |
| Spring Boot | 3.2.6 |
| Spring Cloud | 2023.0.1 |
| Port | `8091` |
| Database | PostgreSQL |
| Docker image | `hunayhub97/flight-server` |
| Container name | `flight` |

---

## Responsibilities

- Flight CRUD operations
- Flight search by criteria
- Expose flight data to `customer-service` and `booking-service` via OpenFeign
- Load-balanced discovery via Eureka (`spring-cloud-starter-loadbalancer`)

---

## Database

- PostgreSQL (runtime driver)
- Hibernate DDL: `update`
- Dialect: `PostgreSQLDialect`

---

## REST Endpoints

Base path: `/flight` (also reachable via Gateway at `/flight/**`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/flight/...` | Flight listing / search |
| `GET` | `/flight/{id}` | Get flight by ID |
| `POST` | `/flight/...` | Create flight |
| `PUT` | `/flight/...` | Update flight |
| `DELETE` | `/flight/...` | Delete flight |

*(Exact controller paths depend on the implemented FlightController — consult the controller class for final mappings.)*

---

## Inter-Service Clients (OpenFeign)

- Calls other services as needed; primarily *called by* `customer-service` (`ApiClientForFlight`) and `booking-service` (`ApiClientForFlight`).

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
- `spring-cloud-starter-loadbalancer`
- `modelmapper`, `hibernate-validator`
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

Container: `flight`, ports `8091:8091`, depends on `service-reg` and `postgres`.

---
