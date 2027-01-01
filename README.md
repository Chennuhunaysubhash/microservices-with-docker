# Airline Management System — Microservices Architecture

A scalable **Airline Management System** built with **Java 17**, **Spring Boot 3.2.x**, and **Spring Cloud 2023.0.x**.  
The system is containerized with **Docker** and uses **PostgreSQL**, **Eureka Service Discovery**, **Spring Cloud Config**, **Spring Cloud Gateway**, **Zipkin (distributed tracing)**, **RabbitMQ (event-driven messaging)**, and **Resilience4j circuit breakers**.

Each capability is implemented as an independent Spring Boot microservice, following the **database-per-service** pattern.

---

## 📋 Table of Contents

1. [Project Overview](#-project-overview)
2. [Technologies & Tools](#-technologies--tools)
3. [Architecture](#-architecture)
4. [Services Summary](#-services-summary)
5. [Docker & Infrastructure](#-docker--infrastructure)
6. [Docker Hub Images](#-docker-hub-images)
7. [Configuration Profiles](#-configuration-profiles)
7. [Inter-Service Communication](#-inter-service-communication)
8. [Resilience & Observability](#-resilience--observability)
9. [Getting Started](#-getting-started)
10. [Service Detail: config-server](#service-detail-config-server)
11. [Service Detail: eureka-service-main](#service-detail-eureka-service-main)
12. [Service Detail: eureka-server](#service-detail-eureka-server)
13. [Service Detail: gateway-service](#service-detail-gateway-service)
14. [Service Detail: customer-service](#service-detail-customer-service)
15. [Service Detail: flight-service](#service-detail-flight-service)
16. [Service Detail: booking-service](#service-detail-booking-service)
17. [Service Detail: payment-service](#service-detail-payment-service)
18. [Service Detail: invoice-service](#service-detail-invoice-service)
19. [Repository Structure](#-repository-structure)
20. [flight_ticket_app_pending](#-flight_ticket_app_pending)
21. [License & Author](#-license--author)

---

## 📋 Project Overview

The application manages flight scheduling, passenger/customer management, booking & ticketing, payments, and invoicing.  
Designed and developed as a highly scalable microservices architecture ensuring efficient management of flight scheduling, passenger management, booking, and cargo logistics. The system is containerized with Docker, ensuring high availability, fault tolerance, and seamless scalability.

### Key Features

- ✅ Flight Scheduling & Management — Create, update, and manage flight schedules dynamically
- ✅ Passenger Management — Handle passenger data, check-ins, and seating
- ✅ Booking & Ticketing System — Enable seamless booking, ticket issuance, and cancellations
- ✅ Role-Based Access Control (RBAC) — Secured with Spring Security for administrators, staff, and customers
- ✅ RESTful APIs — Built using Spring Boot for secure and optimized communication
- ✅ Microservices Communication — Implemented Apache Kafka / RabbitMQ for event-driven messaging
- ✅ Database Management — Used PostgreSQL, MySQL, and H2 Database for in-memory testing
- ✅ Containerization & Orchestration — Deployed using Docker & Kubernetes for scalability
- ✅ CI/CD Integration — Managed with GitHub, ensuring smooth collaboration and deployment

---

## 🛠 Technologies & Tools

| Category | Technology |
|----------|------------|
| Language | Java 17 |
| Framework | Spring Boot 3.2.x |
| Spring Cloud | 2023.0.x |
| Service Discovery | Netflix Eureka |
| Config Server | Spring Cloud Config |
| API Gateway | Spring Cloud Gateway |
| Inter-service Sync | OpenFeign (REST) |
| Async Messaging | RabbitMQ / Spring AMQP |
| Databases | PostgreSQL (prod/docker), H2 (test) |
| ORM | Spring Data JPA / Hibernate |
| Tracing | Zipkin + Brave + Micrometer |
| Circuit Breaker | Resilience4j |
| Validation | Jakarta Validation |
| Build Tool | Maven |
| Containerization | Docker / Docker Compose |
| Orchestration | Kubernetes (k8s profiles available) |
| API Testing | Postman |

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENT / POSTMAN                            │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    API GATEWAY (Port 9191)                          │
│  /customer/**  →  customer-service                                  │
│  /flight/**    →  flight-service                                    │
│  /booking/**   →  booking-service                                   │
│  /payment/**   →  payment-service                                   │
│  /invoice/**   →  invoice-service                                   │
└──────────────────────────┬──────────────────────────────────────────┘
                           │  (Eureka discovery + lb://)
                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│  customer (8090) │ flight (8091) │ booking (8092)                    │
│  payment (8093)  │ invoice (8094)│ eureka (8761)                     │
│  config-server (8888)                                          │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
   PostgreSQL        RabbitMQ           Zipkin
   (per service)    (async events)    (distributed tracing)
```

---

## 📦 Services Summary

| # | Service | Port | Responsibility | Database |
|---|---------|------|----------------|----------|
| 1 | `config-server` | 8888 | Centralized configuration for all services | — |
| 2 | `eureka-service-main` | 8761 | Service registration & discovery (Eureka Server) | — |
| 3 | `gateway-service` | 9191 | API Gateway — routes requests to backend services | — |
| 4 | `customer-service` | 8090 | Passenger registration, login, password reset, profile | `air_line_database_customer` |
| 5 | `flight-service` | 8091 | Flight scheduling & management | PostgreSQL |
| 6 | `booking-service` | 8092 | Booking & ticketing, cancellations, status updates | PostgreSQL |
| 7 | `payment-service` | 8093 | Payment processing (async via RabbitMQ) | PostgreSQL |
| 8 | `invoice-service` | 8094 | Invoice generation | PostgreSQL |

> Note: `eureka-server` and `eureka-service-main` are duplicate Eureka server modules.  
> `flight_ticket_app_pending/` is a mirrored/backup copy of all services.

---

## 🐳 Docker & Infrastructure

A `docker-compose.yaml` is located inside `customer-service/`. It spins up:

| Container | Image | Port | Purpose |
|-----------|-------|------|---------|
| `customer-server` | `hunayhub97/customer-server` | 8090 | Customer service |
| `flight-server` | `hunayhub97/flight-server` | 8091 | Flight service |
| `booking-server` | `hunayhub97/booking-server` | 8092 | Booking service |
| `payment-server` | `hunayhub97/payment-server` | 8093 | Payment service |
| `invoice-server` | `hunayhub97/invoice-server` | 8094 | Invoice service |
| `service-reg` | `hunayhub97/service-reg` | 8761 | Eureka service registry |
| `gateway-service` | `hunayhub97/gateway-service` | 9191 | API Gateway |
| `postgres_container` | `postgres` | 5432 | PostgreSQL database |
| `pgadmin_container` | `dpage/pgadmin4` | 5050 | PostgreSQL admin UI |
| `zipkin` | `openzipkin/zipkin` | 9411 | Distributed tracing UI |
| `rabbitmq` | `rabbitmq:3-management` | 5672 / 15672 | Message broker |

Networks: `microservice-network` and `postgres` (bridge).  
Volumes: `postgres`, `pgadmin`.

### Access Points (Docker)

| Service | URL |
|---------|-----|
| API Gateway | http://localhost:9191 |
| Eureka Dashboard | http://localhost:8761 |
| Zipkin UI | http://localhost:9411 |
| RabbitMQ Management | http://localhost:15672 |
| pgAdmin | http://localhost:5050 |
| Customer API | http://localhost:8090/customer |
| Flight API | http://localhost:8091/flight |
| Booking API | http://localhost:8092/booking |
| Payment API | http://localhost:8093/payment |
| Invoice API | http://localhost:8094/invoice |
| Config Server | http://localhost:8888 |

### 📦 Docker Hub Images

All microservice images are hosted on Docker Hub under the organization **hunayhub97**:  
🔗 https://hub.docker.com/u/hunayhub97

| Service | Docker Hub Image | Pull Command |
|---------|-----------------|--------------|
| Customer Service | `hunayhub97/customer-server` | `docker pull hunayhub97/customer-server` |
| Flight Service | `hunayhub97/flight-server` | `docker pull hunayhub97/flight-server` |
| Booking Service | `hunayhub97/booking-server` | `docker pull hunayhub97/booking-server` |
| Payment Service | `hunayhub97/payment-server` | `docker pull hunayhub97/payment-server` |
| Invoice Service | `hunayhub97/invoice-server` | `docker pull hunayhub97/invoice-server` |
| Service Registry (Eureka) | `hunayhub97/service-reg` | `docker pull hunayhub97/service-reg` |
| API Gateway | `hunayhub97/gateway-service` | `docker pull hunayhub97/gateway-service` |

**Example usage:**
```bash
# Pull all airline microservice images
docker pull hunayhub97/customer-server
docker pull hunayhub97/flight-server
docker pull hunayhub97/booking-server
docker pull hunayhub97/payment-server
docker pull hunayhub97/invoice-server
docker pull hunayhub97/service-reg
docker pull hunayhub97/gateway-service

# Run a single service (example: customer-service)
docker run -p 8090:8090 --name customer \
  -e SPRING_PROFILES_ACTIVE=docker \
  -e EUREKA_CLIENT_SERVICEUL_DEFAULTZONE=http://service-reg:8761/eureka \
  hunayhub97/customer-server
```

> **Note:** These images are built from the `Dockerfile` in each service module (e.g., `customer-service/Dockerfile`, `eureka-service-main/Dockerfile`) and pushed to Docker Hub under the `hunayhub97` organization.

---

## ⚙ Configuration Profiles

Each service supports three profiles via `application-*.properties`:

| Profile | File | Use Case |
|---------|------|----------|
| `default` | `application.properties` | Local development (`localhost`) |
| `docker` | `application-docker.properties` | Docker Compose (container hostnames) |
| `k8s` | `application-k8s.properties` | Kubernetes deployment |

Example Docker profile datasource: `jdbc:postgresql://postgres:5432/air_line_database_customer`  
Example Eureka URL in Docker: `http://service-reg:8761/eureka/`

---

## 🔁 Inter-Service Communication

| Flow | Mechanism | Direction |
|------|-----------|-----------|
| Customer → Flight | OpenFeign (REST) | Sync |
| Customer → Booking | OpenFeign (REST) | Sync |
| Booking → Customer | OpenFeign (REST) | Sync |
| Booking → Flight | OpenFeign (REST) | Sync |
| Booking → Payment | RabbitMQ / Spring AMQP | Async (event-driven) |
| All services → Config Server | Spring Cloud Config | Sync (startup) |
| All services → Eureka | Netflix Eureka Client | Sync (registration) |
| All services → Zipkin | Brave / Micrometer | Async (tracing) |

### Key async flow
`booking-service` publishes payment events via `PaymentMessageProducer` → RabbitMQ → consumed by `payment-service`.

---

## 🔒 Resilience & Observability

- **Resilience4j Circuit Breaker**: e.g. `customerBreaker` on customer-service with sliding window, failure rate threshold, and automatic transition from open → half-open.
- **Distributed Tracing**: Zipkin + Brave with `management.tracing.sampling.probability=1.0`.
- **Actuator**: Health endpoints exposed (`management.endpoints.web.exposure.include=*`).
- **Global Exception Handling**: `@RestControllerAdvice` in each service with custom exceptions (`ResourceNotFoundException`, `DuplicateUsernameException`, `BookingAlreadyCanceledException`, `PaymentServerNotRespondException`, etc.).

---

## 🚀 Getting Started

### Prerequisites
- Java 17+
- Maven 3.x
- Docker & Docker Compose
- PostgreSQL (if running locally without Docker)

### Build all services
```bash
# From each service folder
./mvnw clean package -DskipTests
# or
mvn clean package -DskipTests
```

### Run with Docker Compose
```bash
cd customer-service
docker-compose up --build
```

---

## Service Detail: config-server

### Centralized Configuration Server

**Overview**  
The `config-server` is a **Spring Cloud Config Server** that provides externalized configuration to all microservices. Services fetch their properties at startup via `spring.config.import=optional:configserver:http://config-server:8888`.

It registers with Eureka so clients can discover it, though it is typically accessed at a fixed URL (`localhost:8888` or `config-server:8888` in Docker).  
It does **not** own a database.

| Item | Value |
|------|-------|
| Group / Artifact | `com.airline` / `config-server` |
| Version | `0.0.1-SNAPSHOT` |
| Java | 17 |
| Spring Boot | 3.2.7 |
| Spring Cloud | 2023.0.2 |
| Port | `8888` |
| Database | None |

**Responsibilities**
- Serve configuration properties to all client microservices
- Support environment-specific profiles (default, docker, k8s)
- Register with Eureka for discovery
- Enable centralized, environment-agnostic configuration management

**Dependencies (notable)**
- `spring-cloud-config-server`
- `spring-cloud-starter-netflix-eureka-client`
- `spring-boot-starter-test` (test scope)

**Configuration**  
Client services reference it via:
```properties
spring.config.import=optional:configserver:http://config-server:8888
spring.cloud.config.uri=http://localhost:8888/
```

**Build & Run**
```bash
./mvnw clean package -DskipTests
./mvnw spring-boot:run
# Access config at: http://localhost:8888/{application}/{profile}
```

---

## Service Detail: eureka-service-main

### Service Discovery Server (Eureka) — Main

**Overview**  
The `eureka-service-main` is the primary **Netflix Eureka Server**. All microservices register themselves with this server and discover other services through it. It enables client-side load balancing and dynamic service location in the microservices architecture.

> Note: There is also an `eureka-server/` module in the repository — an alternative/duplicate Eureka server implementation. `eureka-service-main` is the main variant and includes a `Dockerfile`.

It does **not** own a database.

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

**Responsibilities**
- Service registration: microservices register on startup
- Service discovery: clients lookup service instances by `spring.application.name`
- Health monitoring of registered instances
- Enable `lb://SERVICE-NAME` load balancing in Gateway and OpenFeign clients

**Eureka Configuration (`application.properties`)**
```properties
spring.application.name=eureka-service-main

eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
eureka.instance.prefer-ip-address=true
server.port=8761
```

The server disables self-registration (`register-with-eureka=false`) because it is the registry itself, not a client.

**Dependencies (notable)**
- `spring-boot-starter-web`
- `spring-cloud-starter-netflix-eureka-server`
- `spring-boot-starter-test` (test scope)

**Docker**  
**Dockerfile** present in this module.  
In `docker-compose.yaml` (lives in `customer-service/`):  
- Container: `service-reg`, Ports: `8761:8761`, Depends on: `rabbitmq`, `zipkin`, `postgres`, `pgadmin`

**Build & Run**
```bash
./mvnw clean package -DskipTests
./mvnw spring-boot:run
# Eureka dashboard at http://localhost:8761
```

---

## Service Detail: eureka-server

### Service Discovery Server (Eureka) — Alternative Module

**Overview**  
The `eureka-server` is an alternative **Netflix Eureka Server** module, functionally similar to `eureka-service-main`. It provides service registration and discovery for the microservices ecosystem.

It does **not** own a database.

> Note: `eureka-service-main/` is the primary Eureka variant (includes a Dockerfile). This module is a secondary/duplicate implementation.

| Item | Value |
|------|-------|
| Group / Artifact | `com.airline` / `eureka-server` |
| Version | `0.0.1-SNAPSHOT` |
| Java | 17 |
| Spring Boot | 3.2.6 |
| Spring Cloud | 2023.0.1 |
| Port | `8761` |
| Database | None |

**Responsibilities**
- Service registration and discovery
- Enable client-side load balancing via Eureka clients
- Health monitoring of registered microservice instances

**Dependencies (notable)**
- `spring-boot-starter-web`
- `spring-cloud-starter-netflix-eureka-server`
- `spring-boot-starter-test` (test scope)

**Build & Run**
```bash
./mvnw clean package -DskipTests
./mvnw spring-boot:run
# Eureka dashboard at http://localhost:8761
```

---

## Service Detail: gateway-service

### API Gateway Microservice

**Overview**  
The `gateway-service` is the single entry point for all client requests. Built with **Spring Cloud Gateway**, it routes incoming HTTP requests to the appropriate backend microservice using Eureka-based service discovery (`lb://SERVICE-NAME`).

It does **not** own a database.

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

**Responsibilities**
- Route requests to backend services based on path predicates
- Client-side load balancing via Eureka (`lb://`)
- Distributed tracing via Zipkin / Brave
- Actuator health endpoints

**Gateway Routes**  
Configured in `application.properties`:

| Route ID | Backend Service | URI | Predicate |
|----------|-----------------|-----|-----------|
| `CUSTOMER-SERVICE` | `customer-service` | `lb://CUSTOMER-SERVICE` | `/customer/**` |
| `FLIGHT-SERVICE` | `flight-service` | `lb://FLIGHT-SERVICE` | `/flight/**` |
| `BOOKING-SERVICE` | `booking-service` | `lb://BOOKING-SERVICE` | `/booking/**` |
| `PAYMENT-SERVICE` | `payment-service` | `lb://PAYMENT-SERVICE` | `/payment/**` |
| `INVOICE-SERVICE` | `invoice-service` | `lb://INVOICE-SERVICE` | `/invoice/**` |

Example: `GET http://localhost:9191/customer/all` → routed to `customer-service:8090/customer/all`.

**Dependencies (notable)**
- `spring-cloud-starter-gateway`
- `spring-cloud-starter-netflix-eureka-client`
- `spring-boot-starter-actuator`
- Tracing: Brave, Zipkin, Micrometer, Feign Micrometer, Micrometer Observation

**Configuration Profiles**
| Profile | File | Notes |
|---------|------|-------|
| default | `application.properties` | Local dev |
| docker | `application-docker.properties` | Container hostnames |

**Build & Run**
```bash
./mvnw clean package -DskipTests
./mvnw spring-boot:run
# Docker Compose (orchestration lives in customer-service/)
cd ../customer-service
docker-compose up --build
```
Container: `gateway-service`, ports `9191:9191`, depends on `service-reg`.

---

## Service Detail: customer-service

### Passenger / Customer Management Microservice

**Overview**  
The `customer-service` handles all passenger-related operations: customer registration, authentication, profile management, password reset/forget, and flight/booking lookups. It communicates with `flight-service` and `booking-service` via OpenFeign (synchronous REST).

It owns its own PostgreSQL database: **`air_line_database_customer`**.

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

**Responsibilities**
- Customer CRUD (create, read, update, delete)
- Duplicate email/username check
- Password update & forget-password flows
- Flight search & details (delegated to `flight-service`)
- Booking creation, cancellation, and listing by customer
- Circuit breaker protection (`customerBreaker`) via Resilience4j
- Distributed tracing via Zipkin / Brave

**Database Entity: `Customer`**  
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

**REST Endpoints**  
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

**Inter-Service Clients (OpenFeign)**
- `ApiClientForFlight` → calls `flight-service` (port 8091)
- `ApiClientForBooking` → calls `booking-service` (port 8092)

Service URLs (from `application.properties`):
- `customer-service.url=http://localhost:8090`
- `flight-service.url=http://localhost:8091`
- `booking-service.url=http://localhost:8092`
- `payment-service.url=http://localhost:8093`
- `invoice-service.url=http://localhost:8094`

**Configuration Profiles**
| Profile | File | Notes |
|---------|------|-------|
| default | `application.properties` | Local dev, `localhost:5432`, config server at `localhost:8888` |
| docker | `application-docker.properties` | Container hostnames: `postgres:5432`, `config-server:8888`, `service-reg:8761`, `zipkin:9411` |
| k8s | `application-k8s.properties` | Kubernetes deployment |

**Docker Profile Highlights**
- `spring.datasource.url=jdbc:postgresql://postgres:5432/air_line_database_customer`
- `eureka.client.serviceUrl.defaultZone=http://service-reg:8761/eureka/`
- `spring.config.import=optional:configserver:http://config-server:8888`
- `SPRING_PROFILES_ACTIVE=docker`

**Dependencies (notable)**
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

**Exceptions & Handlers**
- `ResourceNotFoundException`, `DuplicateUsernameException`, `DataNotFoundException`
- `BookingAlreadyCanceledException`, `ServiceDownException`
- `GlobalExceptionHandler` (`@RestControllerAdvice`)
- `DrmClientErrorDecoder` (Feign error decoder)
- `NotFoundException`, `InternalServerErrorException`, `BadRequestException` (handlers)

**Dockerfile**
```dockerfile
FROM openjdk:17
LABEL maintainer="hunaysubhash.net"
ADD target/customer-service-0.0.1-SNAPSHOT.jar customer-service.jar
ENTRYPOINT ["java", "-jar", "customer-service.jar"]
```

**docker-compose.yaml** (inside this folder): orchestrates all 8 services + postgres + pgadmin + zipkin + rabbitmq.  
Container: `customer`, ports `8090:8090`, depends on `service-reg` and `postgres`.

**Build & Run**
```bash
./mvnw clean package -DskipTests
./mvnw spring-boot:run
# Run with docker profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=docker
# Docker Compose (from this folder)
docker-compose up --build
```

---

## Service Detail: flight-service

### Flight Scheduling & Management Microservice

**Overview**  
The `flight-service` manages flight schedules: create, update, search, and retrieve flight details. It is called by `customer-service` and `booking-service` via OpenFeign.

It owns its own PostgreSQL database and uses Spring Cloud Config + Eureka for externalized configuration and service discovery.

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

**Responsibilities**
- Flight CRUD operations
- Flight search by criteria
- Expose flight data to `customer-service` and `booking-service` via OpenFeign
- Load-balanced discovery via Eureka (`spring-cloud-starter-loadbalancer`)

**Database**
- PostgreSQL (runtime driver)
- Hibernate DDL: `update`
- Dialect: `PostgreSQLDialect`

**REST Endpoints**  
Base path: `/flight` (also reachable via Gateway at `/flight/**`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/flight/...` | Flight listing / search |
| `GET` | `/flight/{id}` | Get flight by ID |
| `POST` | `/flight/...` | Create flight |
| `PUT` | `/flight/...` | Update flight |
| `DELETE` | `/flight/...` | Delete flight |

*(Exact controller paths depend on the implemented FlightController — consult the controller class for final mappings.)*

**Inter-Service Clients (OpenFeign)**  
Primarily *called by* `customer-service` (`ApiClientForFlight`) and `booking-service` (`ApiClientForFlight`).

**Configuration Profiles**
| Profile | File | Notes |
|---------|------|-------|
| default | `application.properties` | Local dev |
| docker | `application-docker.properties` | Container hostnames |
| k8s | `application-k8s.properties` | Kubernetes |

**Dependencies (notable)**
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

**Build & Run**
```bash
./mvnw clean package -DskipTests
./mvnw spring-boot:run
# Docker Compose (orchestration lives in customer-service/)
cd ../customer-service
docker-compose up --build
```
Container: `flight`, ports `8091:8091`, depends on `service-reg` and `postgres`.

---

## Service Detail: booking-service

### Booking & Ticketing Microservice

**Overview**  
The `booking-service` manages flight bookings, ticket issuance, cancellations, and booking status updates. It coordinates with `customer-service`, `flight-service`, and `payment-service`. Payment events are published asynchronously to **RabbitMQ** for consumption by `payment-service`.

It owns its own PostgreSQL database.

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

**Responsibilities**
- Create, read, update, delete bookings
- List bookings by customer ID (`cid`)
- Update booking status
- Cancel bookings (blocks if status is "Payment pending")
- Publish payment events to RabbitMQ
- Call `customer-service`, `flight-service`, and `payment-service` via OpenFeign
- Global exception handling

**Database Entity: `Booking`**  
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

**REST Endpoints**  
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

**Inter-Service Clients (OpenFeign)**
- `ApiClientForPayment` → `payment-service`
- `ApiClientForFlight` → `flight-service`
- `ApiClientForCustomer` → `customer-service`

**Async Messaging (RabbitMQ / Spring AMQP)**

| Component | Purpose |
|-----------|---------|
| `RabbitMQConfiguration` | RabbitMQ queue/exchange configuration |
| `PaymentMessageProducer` | Sends `PaymentDTO` messages to RabbitMQ |
| `spring-boot-starter-amqp` | AMQP support |

Flow: `booking-service` → `PaymentMessageProducer.sendPayment(paymentDTO)` → RabbitMQ → `payment-service`.

**Configuration Profiles**
| Profile | File | Notes |
|---------|------|-------|
| default | `application.properties` | Local dev |
| docker | `application-docker.properties` | Container hostnames |
| k8s | `application-k8s.properties` | Kubernetes |

**Dependencies (notable)**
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

**Exceptions**
- `ResourceNotFoundException`, `DataNotFoundException`, `DuplicateUsernameException`
- `BookingAlreadyCanceledException`, `PaymentServerNotRespondException`
- `GlobalExceptionHandler` (`@RestControllerAdvice`)

**Build & Run**
```bash
./mvnw clean package -DskipTests
./mvnw spring-boot:run
# Docker Compose (orchestration lives in customer-service/)
cd ../customer-service
docker-compose up --build
```
Container: `booking`, ports `8092:8092`, depends on `service-reg` and `postgres`.

---

## Service Detail: payment-service

### Payment Processing Microservice

**Overview**  
The `payment-service` handles payment processing for bookings. It receives payment events asynchronously from `booking-service` via **RabbitMQ** (Spring AMQP). It owns its own PostgreSQL database.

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

**Responsibilities**
- Process payments for bookings
- Consume payment events from RabbitMQ (published by `booking-service`)
- Store payment records in PostgreSQL
- Register with Eureka and fetch config from Config Server

**Async Messaging (RabbitMQ / Spring AMQP)**
- Dependency: `spring-boot-starter-amqp`
- Receives `PaymentDTO` messages sent by `booking-service`'s `PaymentMessageProducer`.

**Database**
- PostgreSQL (runtime driver)
- Hibernate DDL: `update`
- Dialect: `PostgreSQLDialect`

**REST Endpoints**  
Base path: `/payment` (also reachable via Gateway at `/payment/**`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/payment/...` | Process payment |
| `GET` | `/payment/...` | Retrieve payment records |

*(Consult the PaymentController for exact mappings.)*

**Configuration Profiles**
| Profile | File | Notes |
|---------|------|-------|
| default | `application.properties` | Local dev |
| docker | `application-docker.properties` | Container hostnames |
| k8s | `application-k8s.properties` | Kubernetes |

**Dependencies (notable)**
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

**Build & Run**
```bash
./mvnw clean package -DskipTests
./mvnw spring-boot:run
# Docker Compose (orchestration lives in customer-service/)
cd ../customer-service
docker-compose up --build
```
Container: `payment`, ports `8093:8093`, depends on `service-reg` and `postgres`.

---

## Service Detail: invoice-service

### Invoice Generation Microservice

**Overview**  
The `invoice-service` generates invoices for completed bookings/payments. It owns its own PostgreSQL database and registers with Eureka, fetching configuration from the Config Server.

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

**Responsibilities**
- Generate invoices
- Store invoice records in PostgreSQL
- Service discovery via Eureka
- Externalized configuration via Spring Cloud Config

**Database**
- PostgreSQL (runtime driver)
- Hibernate DDL: `update`
- Dialect: `PostgreSQLDialect`

**REST Endpoints**  
Base path: `/invoice` (also reachable via Gateway at `/invoice/**`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/invoice/...` | Create invoice |
| `GET` | `/invoice/...` | Retrieve invoices |

*(Consult the InvoiceController for exact mappings.)*

**Configuration Profiles**
| Profile | File | Notes |
|---------|------|-------|
| default | `application.properties` | Local dev |
| docker | `application-docker.properties` | Container hostnames |
| k8s | `application-k8s.properties` | Kubernetes |

**Dependencies (notable)**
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

**Build & Run**
```bash
./mvnw clean package -DskipTests
./mvnw spring-boot:run
# Docker Compose (orchestration lives in customer-service/)
cd ../customer-service
docker-compose up --build
```
Container: `invoice`, ports `8094:8094`, depends on `service-reg` and `postgres`.

---

## 📂 Repository Structure

```
microservices-with-docker/
├── README.md                      <- this file
├── details.md                     <- original project summary
├── booking-service/               <- Booking & ticketing microservice
│   ├── README.md
│   ├── pom.xml
│   ├── Dockerfile                 (not present)
│   ├── mvnw / mvnw.cmd
│   ├── .mvn/
│   └── src/
│       ├── main/
│       │   ├── java/com/airline/booking_service/
│       │   │   ├── controller/
│       │   │   ├── service/ + imp/
│       │   │   ├── repository/
│       │   │   ├── entity/
│       │   │   ├── dto/
│       │   │   ├── exception/
│       │   │   ├── openfeign/
│       │   │   └── message/       (RabbitMQ producer)
│       │   └── resources/
│       │       ├── application.properties
│       │       ├── application-docker.properties
│       │       └── application-k8s.properties
│       └── test/
├── config-server/                 <- Centralized config server
│   ├── README.md
│   └── ...
├── customer-service/              <- Customer/passenger microservice + docker-compose.yaml
│   ├── README.md
│   ├── Dockerfile
│   ├── docker-compose.yaml        <- orchestrates ALL services + infra
│   ├── pom.xml
│   ├── mvnw / mvnw.cmd
│   └── src/
├── eureka-server/                 <- Eureka discovery server (alt)
│   ├── README.md
│   └── ...
├── eureka-service-main/           <- Eureka discovery server (main, with Dockerfile)
│   ├── README.md
│   ├── Dockerfile
│   └── ...
├── flight-service/                <- Flight scheduling microservice
│   ├── README.md
│   └── ...
├── gateway-service/               <- API Gateway microservice
│   ├── README.md
│   └── ...
├── invoice-service/               <- Invoice microservice
│   ├── README.md
│   └── ...
├── payment-service/               <- Payment microservice
│   ├── README.md
│   └── ...
└── flight_ticket_app_pending/     <- Mirrored/backup copy of all services
    ├── README.md
    └── (each service mirrored above)
```

Each service is a standalone Maven module:
```
<service>/
├── pom.xml
├── Dockerfile                      (present in customer-service, eureka-service-main)
├── docker-compose.yaml             (present in customer-service)
├── mvnw / mvnw.cmd
├── .mvn/
├── src/
│   ├── main/
│   │   ├── java/com/airline/<service>/
│   │   │   ├── controller/
│   │   │   ├── service/ + imp/
│   │   │   ├── repository/
│   │   │   ├── entity/
│   │   │   ├── dto/
│   │   │   ├── exception/
│   │   │   ├── handler/
│   │   │   ├── openfeign/
│   │   │   └── message/            (booking-service only)
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application-docker.properties
│   │       └── application-k8s.properties
│   └── test/
└── .gitignore
```

---

## 📁 flight_ticket_app_pending

### Mirrored / Backup Copy of All Services

**Overview**  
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

**Purpose**  
This folder appears to be a **pending or backup version** of the full microservices suite. Each sub-module mirrors the structure of its root counterpart (Maven `pom.xml`, `src/main/java`, `src/main/resources` with `application.properties`, `application-docker.properties`, `application-k8s.properties`).

**Contents per Service**  
Each service under `flight_ticket_app_pending/` contains:
| File / Folder | Description |
|---------------|-------------|
| `pom.xml` | Maven build file (`com.airline` group) |
| `src/main/java/com/airline/<service>/...` | Java source (controllers, services, entities, DTOs, exceptions, OpenFeign clients, etc.) |
| `src/main/resources/application.properties` | Local dev configuration |
| `src/main/resources/application-docker.properties` | Docker Compose configuration |
| `src/main/resources/application-k8s.properties` | Kubernetes configuration |
| `mvnw` / `mvnw.cmd` | Maven wrapper |

**How to Use**  
If you need to switch to the pending version:
1. Compare each service between `flight_ticket_app_pending/<service>/` and the root `/<service>/`.
2. Copy the desired files over, or point your build/CI to the pending folder.
3. Rebuild with `./mvnw clean package -DskipTests`.

> No `docker-compose.yaml` or `Dockerfile` is present in this folder (they exist only in root `customer-service/` and `eureka-service-main/`).

---

## 📄 License & Author

 
Docker images pushed to: `hunayhub97/*`

---
