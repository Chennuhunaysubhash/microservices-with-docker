# customer-service

**Passenger / Customer Management Microservice**

---

## Overview

The `customer-service` handles all passenger-related operations: customer registration, authentication, profile management, password reset/forget, and flight/booking lookups. It communicates with `flight-service` and `booking-service` via OpenFeign (synchronous REST).

It owns its own PostgreSQL database: **`air_line_database_customer`**.

---

## Key Facts

| Item | Value |
|------|-------|
| Group / Artifact | `com.airline` / `customer-service` |
| Version | `0.0.1-SNAPSHOT` |
| Java | 17 |
| Spring Boot | 3.2.6 |
| Spring Cloud | 2023.0.1 |
| Port | `8090` |
| Database | PostgreSQL (`air_line_database_customer`) |
| Docker image | `hunayhub97/customer-server` |
| Container name | `customer` |

---

## Responsibilities

- Customer CRUD (create, read, update, delete)
- Duplicate email/username check
- Password update & forget-password flows
- Flight search & details (delegated to `flight-service`)
- Booking creation, cancellation, and listing by customer
- Circuit breaker protection (`customerBreaker`) via Resilience4j
- Distributed tracing via Zipkin / Brave

---

## Database Entity: `Customer`

Table: `customer`

| Field | Type | Constraints |
|-------|------|-------------|
| `id` | int | `@Id`, sequence `customer_seq` (initial 11) |
| `name` | String | — |
| `phoneNumber` | String | `@Column(unique=true)`, length 10–12 |
| `email` | String | `@Email`, not empty |
| `password` | String | `@Column(unique=true)`, length 8–16 |
| `county` | String | `@Column(unique=true)`, size ≥ 3 |
| `city` | String | `@Column(unique=true)`, size ≥ 2 |

---

## REST Endpoints

Base path: `/customer` (also reachable via Gateway at `/customer/**`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/customer/all` | List all customers |
| `GET` | `/customer/{id}` | Get customer by ID |
| `GET` | `/customer/v1/{id}` | Get customer by ID (v1, not pushed to docker/jar) |
| `DELETE` | `/customer/delete/{id}` | Delete customer by ID |
| `POST` | `/customer/add` | Register a new customer |
| `PUT` | `/customer/update` | Update customer profile |
| `PUT` | `/customer/password` | Update password (with old password check) |
| `PUT` | `/customer/forget/password` | Forget password reset |
| `GET` | `/customer/flight/open/{id}` | Get flight by ID (via flight-service) |
| `GET` | `/customer/flight/all` | List all flights (via flight-service) |
| `PUT` | `/customer/flight/search` | Search flights (via flight-service) |
| `GET` | `/customer/booking/{id}` | Get booking by ID (via booking-service) |
| `GET` | `/customer/my/booking/{cid}` | List bookings by customer ID |
| `POST` | `/customer/booking/ticket` | Create a booking |
| `PUT` | `/customer/booking/cancel` | Cancel a booking |

---

## Inter-Service Clients (OpenFeign)

- `ApiClientForFlight` → calls `flight-service` (port 8091)
- `ApiClientForBooking` → calls `booking-service` (port 8092)

Service URLs (from `application.properties`):
- `customer-service.url=http://localhost:8090`
- `flight-service.url=http://localhost:8091`
- `booking-service.url=http://localhost:8092`
- `payment-service.url=http://localhost:8093`
- `invoice-service.url=http://localhost:8094`

---

## Configuration Profiles

| Profile | File | Notes |
|---------|------|-------|
| default | `application.properties` | Local dev, `localhost:5432`, config server at `localhost:8888` |
| docker | `application-docker.properties` | Container hostnames: `postgres:5432`, `config-server:8888`, `service-reg:8761`, `zipkin:9411` |
| k8s | `application-k8s.properties` | Kubernetes deployment |

### Docker Profile Highlights
- `spring.datasource.url=jdbc:postgresql://postgres:5432/air_line_database_customer`
- `eureka.client.serviceUrl.defaultZone=http://service-reg:8761/eureka/`
- `spring.config.import=optional:configserver:http://config-server:8888`
- `SPRING_PROFILES_ACTIVE=docker`

---

## Dependencies (notable)

- `spring-boot-starter-data-jpa`
- `spring-boot-starter-validation`
- `spring-boot-starter-web`
- `spring-boot-starter-actuator`
- `spring-cloud-starter-netflix-eureka-client`
- `spring-cloud-starter-openfeign`
- `spring-cloud-starter-config`
- `spring-cloud-starter-circuitbreaker-resilience4j`
- `modelmapper`
- `postgresql` (runtime)
- `micrometer-tracing-bridge-brave`, `zipkin-reporter-brave`, `feign-micrometer`, `micrometer-observation`
- `spring-boot-starter-test` (test scope)

---

## Exceptions & Handlers

- `ResourceNotFoundException`
- `DuplicateUsernameException`
- `DataNotFoundException`
- `BookingAlreadyCanceledException`
- `ServiceDownException`
- `GlobalExceptionHandler` (`@RestControllerAdvice`)
- `DrmClientErrorDecoder` (Feign error decoder)
- `NotFoundException`, `InternalServerErrorException`, `BadRequestException` (handlers)

---

## Docker

**Dockerfile** (4 lines):
```dockerfile
FROM openjdk:17
LABEL maintainer="hunaysubhash.net"
ADD target/customer-service-0.0.1-SNAPSHOT.jar customer-service.jar
ENTRYPOINT ["java", "-jar", "customer-service.jar"]
```

**docker-compose.yaml** (inside this folder): orchestrates all 8 services + postgres + pgadmin + zipkin + rabbitmq.  
Container: `customer`, ports `8090:8090`, depends on `service-reg` and `postgres`.

---

## Build & Run

```bash
# Build
./mvnw clean package -DskipTests

# Run locally (default profile)
./mvnw spring-boot:run

# Run with docker profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=docker

# Docker Compose (from this folder)
docker-compose up --build
```

---
