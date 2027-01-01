# gateway-service

**API Gateway Microservice**

---

## Overview

The `gateway-service` is the single entry point for all client requests. Built with **Spring Cloud Gateway**, it routes incoming HTTP requests to the appropriate backend microservice using Eureka-based service discovery (`lb://SERVICE-NAME`).

It does **not** own a database.

---

## Key Facts

| Item | Value |
|------|-------|
| Group / Artifact | `com.airline` / `gateway-service` |
| Version | `0.0.1-SNAPSHOT` |
| Java | 17 |
| Spring Boot | 3.2.7 |
| Spring Cloud | 2023.0.2 |
| Port | `9191` |
| Database | None |
| Docker image | `hunayhub97/gateway-service` |
| Container name | `gateway-service` |

---

## Responsibilities

- Route requests to backend services based on path predicates
- Client-side load balancing via Eureka (`lb://`)
- Distributed tracing via Zipkin / Brave
- Actuator health endpoints

---

## Gateway Routes

Configured in `application.properties`:

| Route ID | Backend Service | URI | Predicate |
|----------|-----------------|-----|-----------|
| `CUSTOMER-SERVICE` | `customer-service` | `lb://CUSTOMER-SERVICE` | `/customer/**` |
| `FLIGHT-SERVICE` | `flight-service` | `lb://FLIGHT-SERVICE` | `/flight/**` |
| `BOOKING-SERVICE` | `booking-service` | `lb://BOOKING-SERVICE` | `/booking/**` |
| `PAYMENT-SERVICE` | `payment-service` | `lb://PAYMENT-SERVICE` | `/payment/**` |
| `INVOICE-SERVICE` | `invoice-service` | `lb://INVOICE-SERVICE` | `/invoice/**` |

Example: `GET http://localhost:9191/customer/all` → routed to `customer-service:8090/customer/all`.

---

## Dependencies (notable)

- `spring-cloud-starter-gateway`
- `spring-cloud-starter-netflix-eureka-client`
- `spring-boot-starter-actuator`
- Tracing: Brave, Zipkin, Micrometer, Feign Micrometer, Micrometer Observation

---

## Configuration Profiles

| Profile | File | Notes |
|---------|------|-------|
| default | `application.properties` | Local dev |
| docker | `application-docker.properties` | Container hostnames |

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

Container: `gateway-service`, ports `9191:9191`, depends on `service-reg`.

---
