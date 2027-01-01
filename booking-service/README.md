# booking-service

**Booking & Ticketing Microservice**

---

## Overview

The `booking-service` manages flight bookings, ticket issuance, cancellations, and booking status updates. It coordinates with `customer-service`, `flight-service`, and `payment-service`. Payment events are published asynchronously to **RabbitMQ** for consumption by `payment-service`.

It owns its own PostgreSQL database.

---

## Key Facts

| Item | Value |
|------|-------|
| Group / Artifact | `com.airline` / `booking-service` |
| Version | `0.0.1-SNAPSHOT` |
| Java | 17 |
| Spring Boot | 3.2.6 |
| Spring Cloud | 2023.0.2 |
| Port | `8092` |
| Database | PostgreSQL |
| Docker image | `hunayhub97/booking-server` |
| Container name | `booking` |

---

## Responsibilities

- Create, read, update, delete bookings
- List bookings by customer ID (`cid`)
- Update booking status
- Cancel bookings (blocks if status is "Payment pending")
- Publish payment events to RabbitMQ
- Call `customer-service`, `flight-service`, and `payment-service` via OpenFeign
- Global exception handling

---

## Database Entity: `Booking`

Table: `booking`

| Field | Type | Constraints |
|-------|------|-------------|
| `id` | long | `@Id`, sequence `booking_seq` (initial 12000) |
| `cid` | int | Customer ID |
| `customerName` | String | size ≥ 3 |
| `flightId` | long | — |
| `flightName` | String | size ≥ 3 |
| `from` | String | size ≥ 3 |
| `to` | String | size ≥ 3 |
| `departure` | String | size ≥ 3 |
| `time` | String | size ≥ 3 |
| `noSeats` | int | — |
| `price` | long | — |
| `total` | long | — |
| `status` | String | e.g. "Payment pending", "Confirmed", "Cancelled" |

---

## REST Endpoints

Base path: `/booking` (also reachable via Gateway at `/booking/**`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/booking/all` | List all bookings |
| `GET` | `/booking/{id}` | Get booking by ID |
| `GET` | `/booking/all/{cid}` | List bookings by customer ID |
| `DELETE` | `/booking/delete/{id}` | Delete booking by ID |
| `POST` | `/booking/add` | Create a new booking |
| `POST` | `/booking/rabbit/add` | Publish payment event to RabbitMQ |
| `PUT` | `/booking/status` | Update booking status |
| `PUT` | `/booking/cancel` | Cancel booking (rejects if "Payment pending") |

---

## Inter-Service Clients (OpenFeign)

- `ApiClientForPayment` → `payment-service`
- `ApiClientForFlight` → `flight-service`
- `ApiClientForCustomer` → `customer-service`

---

## Async Messaging (RabbitMQ / Spring AMQP)

| Component | Purpose |
|-----------|---------|
| `RabbitMQConfiguration` | RabbitMQ queue/exchange configuration |
| `PaymentMessageProducer` | Sends `PaymentDTO` messages to RabbitMQ |
| `spring-boot-starter-amqp` | AMQP support |

Flow: `booking-service` → `PaymentMessageProducer.sendPayment(paymentDTO)` → RabbitMQ → `payment-service`.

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

## Exceptions

- `ResourceNotFoundException`
- `DataNotFoundException`
- `DuplicateUsernameException`
- `BookingAlreadyCanceledException`
- `PaymentServerNotRespondException`
- `GlobalExceptionHandler` (`@RestControllerAdvice`)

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

Container: `booking`, ports `8092:8092`, depends on `service-reg` and `postgres`.

---
