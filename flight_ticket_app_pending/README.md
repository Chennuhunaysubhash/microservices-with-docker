# flight_ticket_app_pending

**Mirrored / Backup Copy of All Services**

---

## Overview

The `flight_ticket_app_pending/` directory is a mirrored copy of all eight microservices found in the root of the repository:

```
flight_ticket_app_pending/
├── booking-service/
├── config-server/
├── customer-service/
├── eureka-server/
├── eureka-service-main/
├── flight-service/
├── gateway-service/
├── invoice-service/
└── payment-service/
```

---

## Purpose

This folder appears to be a **pending or backup version** of the full microservices suite. Each sub-module mirrors the structure of its root counterpart (Maven `pom.xml`, `src/main/java`, `src/main/resources` with `application.properties`, `application-docker.properties`, `application-k8s.properties`).

---

## Contents per Service

Each service under `flight_ticket_app_pending/` contains:

| File / Folder | Description |
|---------------|-------------|
| `pom.xml` | Maven build file (`com.airline` group) |
| `src/main/java/com/airline/<service>/...` | Java source (controllers, services, entities, DTOs, exceptions, OpenFeign clients, etc.) |
| `src/main/resources/application.properties` | Local dev configuration |
| `src/main/resources/application-docker.properties` | Docker Compose configuration |
| `src/main/resources/application-k8s.properties` | Kubernetes configuration |
| `mvnw` / `mvnw.cmd` | Maven wrapper |

---

## How to Use

If you need to switch to the pending version:

1. Compare each service between `flight_ticket_app_pending/<service>/` and the root `/<service>/`.
2. Copy the desired files over, or point your build/CI to the pending folder.
3. Rebuild with `./mvnw clean package -DskipTests`.

> No `docker-compose.yaml` or `Dockerfile` is present in this folder (they exist only in root `customer-service/` and `eureka-service-main/`).

---
