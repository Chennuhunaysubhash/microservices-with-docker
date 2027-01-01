# eureka-service-main

**Service Discovery Server (Eureka)**

---

## Overview

The `eureka-service-main` is the primary **Netflix Eureka Server**. All microservices register themselves with this server and discover other services through it. It enables client-side load balancing and dynamic service location in the microservices architecture.

It does **not** own a database.

> Note: There is also an `eureka-server/` module in the repository — an alternative/duplicate Eureka server implementation. `eureka-service-main` is the main variant and includes a `Dockerfile`.

---

## Key Facts

| Item | Value |
|------|-------|
| Group / Artifact | `com.airline` / `eureka-service-main` |
| Version | `0.0.1-SNAPSHOT` |
| Java | 17 |
| Spring Boot | 3.2.6 |
| Spring Cloud | 2023.0.2 |
| Port | `8761` |
| Database | None |
| Docker image | `hunayhub97/service-reg` |
| Container name | `service-reg` |

---

## Responsibilities

- Service registration: microservices register on startup
- Service discovery: clients lookup service instances by `spring.application.name`
- Health monitoring of registered instances
- Enable `lb://SERVICE-NAME` load balancing in Gateway and OpenFeign clients

---

## Eureka Configuration (`application.properties`)

```properties
spring.application.name=eureka-service-main

eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
eureka.instance.prefer-ip-address=true
server.port=8761
```

The server disables self-registration (`register-with-eureka=false`) because it is the registry itself, not a client.

---

## Dependencies (notable)

- `spring-boot-starter-web`
- `spring-cloud-starter-netflix-eureka-server`
- `spring-boot-starter-test` (test scope)

---

## Docker

**Dockerfile** present in this module.  
In `docker-compose.yaml` (lives in `customer-service/`):

- Container: `service-reg`
- Ports: `8761:8761`
- Depends on: `rabbitmq`, `zipkin`, `postgres`, `pgadmin`

---

## Build & Run

```bash
# Build
./mvnw clean package -DskipTests

# Run locally (Eureka dashboard at http://localhost:8761)
./mvnw spring-boot:run

# Docker Compose (orchestration lives in customer-service/)
cd ../customer-service
docker-compose up --build
```

---
