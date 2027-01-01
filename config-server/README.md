# config-server

**Centralized Configuration Server**

---

## Overview

The `config-server` is a **Spring Cloud Config Server** that provides externalized configuration to all microservices. Services fetch their properties at startup via `spring.config.import=optional:configserver:http://config-server:8888`.

It registers with Eureka so clients can discover it, though it is typically accessed at a fixed URL (`localhost:8888` or `config-server:8888` in Docker).

It does **not** own a database.

---

## Key Facts

| Item | Value |
|------|-------|
| Group / Artifact | `com.airline` / `config-server` |
| Version | `0.0.1-SNAPSHOT` |
| Java | 17 |
| Spring Boot | 3.2.7 |
| Spring Cloud | 2023.0.2 |
| Port | `8888` |
| Database | None |
| Docker image | (defined in docker-compose if present) |

---

## Responsibilities

- Serve configuration properties to all client microservices
- Support environment-specific profiles (default, docker, k8s)
- Register with Eureka for discovery
- Enable centralized, environment-agnostic configuration management

---

## Dependencies (notable)

- `spring-cloud-config-server`
- `spring-cloud-starter-netflix-eureka-client`
- `spring-boot-starter-test` (test scope)

---

## Configuration

`application.properties` + `application-docker.properties` control the config server's own behavior (port, Eureka registration, etc.).

Client services reference it via:
```
spring.config.import=optional:configserver:http://config-server:8888
spring.cloud.config.uri=http://localhost:8888/
```

---

## Build & Run

```bash
# Build
./mvnw clean package -DskipTests

# Run locally
./mvnw spring-boot:run

# Access config at:
# http://localhost:8888/{application}/{profile}
```

---
