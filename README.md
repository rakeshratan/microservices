# Banking Microservices Platform

A production-inspired microservices system simulating core banking workflows — account onboarding, transaction processing, and event-driven notifications — built with Java 17, Spring Boot, and Apache Kafka.

> Inspired by real-world architecture from HSBC UK Account Scaling and Caribbean Bank Auto Loan platforms.

---

## Architecture Overview

```
┌─────────────────┐     REST      ┌──────────────────────┐
│   API Gateway   │ ────────────► │  Account Service     │
│  (Spring Cloud) │               │  (Onboarding / KYC)  │
└─────────────────┘               └──────────┬───────────┘
                                             │ Kafka Event
                                             ▼
┌──────────────────────┐        ┌────────────────────────┐
│  Notification Service│ ◄───── │  Transaction Service   │
│  (Email / SMS alerts)│  Kafka │  (Payments / Transfers)│
└──────────────────────┘        └──────────┬─────────────┘
                                            │
                                            ▼
                                 ┌─────────────────────┐
                                 │   Audit Service     │
                                 │ (Compliance Logging)│
                                 └─────────────────────┘
```

### Services

| Service | Responsibility | Port |
|---|---|---|
| `api-gateway` | Route, auth, rate limiting | 8080 |
| `account-service` | Account creation, KYC onboarding | 8081 |
| `transaction-service` | Payment processing, fund transfers | 8082 |
| `notification-service` | Kafka consumer — email/SMS triggers | 8083 |
| `audit-service` | Compliance event logging | 8084 |

---

## Tech Stack

![Java](https://img.shields.io/badge/Java-17-orange?style=flat-square&logo=java)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-green?style=flat-square&logo=springboot)
![Kafka](https://img.shields.io/badge/Apache_Kafka-3.x-black?style=flat-square&logo=apachekafka)
![Docker](https://img.shields.io/badge/Docker-Compose-blue?style=flat-square&logo=docker)
![MySQL](https://img.shields.io/badge/MySQL-8.x-blue?style=flat-square&logo=mysql)

- **Runtime**: Java 17, Spring Boot 3.x
- **Messaging**: Apache Kafka (event-driven inter-service communication)
- **Database**: MySQL 8 (per-service DB — no shared schema)
- **Security**: Spring Security + JWT-based auth
- **API**: RESTful with OpenAPI / Swagger docs
- **Infra**: Docker Compose for local orchestration
- **Build**: Maven, CI via GitHub Actions

---

## Key Design Decisions

### 1. Event-driven decoupling via Kafka
Account creation triggers a `AccountCreatedEvent` on the `account-events` topic. Transaction Service and Notification Service consume independently — no direct HTTP coupling. This mirrors the pattern used in high-throughput banking systems handling 2M+ daily transactions.

### 2. Database-per-service
Each microservice owns its schema. No cross-service joins. Inter-service data needs go through APIs or events — enforces bounded context boundaries.

### 3. Distributed locking for concurrent transactions
Transaction Service uses Redis-based distributed locks to prevent double-spend race conditions under concurrent load — critical for ticket booking and loan disbursement scenarios.

### 4. Retry + fallback via Spring Retry
All outbound HTTP calls (e.g. credit-check API) are wrapped with `@Retryable` and exponential backoff. Fallback returns a safe default so the system degrades gracefully.

---

## Getting Started

### Prerequisites
- Java 17+
- Docker + Docker Compose
- Maven 3.8+

### Run locally

```bash
# Clone the repo
git clone https://github.com/rakeshratan/microservices.git
cd microservices

# Start Kafka, Zookeeper, MySQL via Docker
docker-compose up -d

# Build all services
mvn clean install

# Start each service
cd account-service && mvn spring-boot:run
cd transaction-service && mvn spring-boot:run
cd notification-service && mvn spring-boot:run
```

### API Docs
Once running, Swagger UI available at:
- Account Service: `http://localhost:8081/swagger-ui.html`
- Transaction Service: `http://localhost:8082/swagger-ui.html`

---

## Project Structure

```
microservices/
├── api-gateway/
│   └── src/main/java/...
├── account-service/
│   ├── src/main/java/com/rakesh/account/
│   │   ├── controller/    # REST endpoints
│   │   ├── service/       # Business logic
│   │   ├── kafka/         # Event producers
│   │   └── repository/    # JPA repos
│   └── src/test/
├── transaction-service/
├── notification-service/
├── audit-service/
├── docker-compose.yml
└── README.md
```

---

## Kafka Topics

| Topic | Producer | Consumer(s) | Description |
|---|---|---|---|
| `account-events` | account-service | notification-service, audit-service | Account created / updated |
| `transaction-events` | transaction-service | notification-service, audit-service | Payment processed |
| `loan-events` | transaction-service | notification-service | Loan status updates |

---

## Sample API

### Create Account
```http
POST /api/v1/accounts
Content-Type: application/json

{
  "customerId": "CUST-10023",
  "accountType": "SAVINGS",
  "currency": "GBP",
  "branch": "UK-LONDON-01"
}
```

**Response:**
```json
{
  "accountId": "ACC-98123",
  "status": "PENDING_KYC",
  "createdAt": "2026-05-24T10:30:00Z",
  "kafkaEventId": "evt-uuid-001"
}
```

---

## Performance Notes

- Load tested with JMeter: 5,000 concurrent requests, p99 < 250ms
- Kafka consumer group lag monitored via Confluent metrics
- Connection pooling configured via HikariCP (max pool: 20)
- API response caching via Spring Cache (Caffeine) for read-heavy endpoints

---

## Roadmap

- [ ] Add circuit breaker via Resilience4j
- [ ] Kubernetes deployment manifests (Helm charts)
- [ ] Distributed tracing via Zipkin / Jaeger
- [ ] gRPC communication between internal services
- [ ] API rate limiting at gateway layer

---

## Author

**Rakesh Kumar** — Senior Software Engineer  
8+ years building distributed backend systems for BFSI and fintech clients (HSBC, American Express, Caribbean Bank).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kr--rakeshratan-blue?style=flat-square&logo=linkedin)](https://linkedin.com/in/kr-rakeshratan)
[![LeetCode](https://img.shields.io/badge/LeetCode-rakeshratan-orange?style=flat-square&logo=leetcode)](https://leetcode.com/u/rakeshratan)
