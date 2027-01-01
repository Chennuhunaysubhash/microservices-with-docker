# eureka-server

**Service Discovery Server (Eureka) — Alternative Module**

---

## Overview

The `eureka-server` is an alternative **Netflix Eureka Server** module, functionally similar to `eureka-service-main`. It provides service registration and discovery for the microservices ecosystem.

It does **not** own a database.

> Note: `eureka-service-main/` is the primary Eureka variant (includes a Dockerfile). This module is a secondary/duplicate implementation.

---

## Key Facts

| Item | Value |
|------|-------|
| Group / Artifact | `com.airline` / `eureka-server` |
| Version | `0.0.1-SNAPSHOT` |
| Java | 17 |
| Spring Boot | 3.2.6 |
| Spring Cloud | 2023.0.1 |
| Port | `8761` |
| Database | None |

---

## Responsibilities

- Service registration and discovery
- Enable client-side load balancing via Eureka clients
- Health monitoring of registered microservice instances

---

## Dependencies (notable)

- `spring-boot-starter-web`
- `spring-cloud-starter-netflix-eureka-server`
- `spring-boot-starter-test` (test scope)

---

## Build & Run

```bash
# Build
./mvnw clean package -DskipTests

# Run locally (Eureka dashboard at http://localhost:8761)
./mvnw spring-boot:run
```

---
