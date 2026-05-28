# 🏋️ AI-Powered Gym Fitness Tracking App

> A production-grade, cloud-native microservices application that tracks your fitness activities and delivers personalized AI-powered workout suggestions using **Google Gemini**.

> ⚠️ **Status**: Backend complete. Frontend and deployment in progress.

---

## 📐 Architecture Overview

<img width="1691" height="930" alt="ChatGPT Image May 17, 2026, 02_03_33 PM" src="https://github.com/user-attachments/assets/7c458725-7e2b-435c-a611-2175747291a9" />

The system is built on a **microservices architecture** with an API Gateway as the single entry point. All services communicate asynchronously via **RabbitMQ**, are discovered through **Eureka**, and are configured centrally via **Spring Cloud Config Server**.

---

## 🧩 Microservices Breakdown

| Service | Responsibility | Database |
|---|---|---|
| **API Gateway** | Routes all client requests, enforces auth via Keycloak | — |
| **User Service** | Manages user profiles and registration | PostgreSQL |
| **Activity Service** | Logs and stores workout/fitness activities | MongoDB |
| **AI Service** | Consumes activity events and generates Gemini-powered suggestions | MongoDB |

---

## 🚀 Features

- 🔐 **Secure Authentication** — OAuth2/OpenID Connect via Keycloak; JWT-based access control enforced at the gateway
- 📊 **Activity Tracking** — Log gym workouts, cardio sessions, and fitness activities with detailed metrics
- 🤖 **AI Fitness Suggestions** — Google Gemini API analyzes your activity data and returns personalized workout recommendations
- ⚡ **Async Event Processing** — Activity events published to RabbitMQ queue; AI Service consumes and processes asynchronously
- 🔍 **Service Discovery** — All microservices register with Eureka Server for dynamic load balancing
- ⚙️ **Centralized Configuration** — Spring Cloud Config Server manages environment configs across all services
- 📱 **Multi-client Ready** — Backend APIs designed to support both web and mobile frontends

---

## 🛠️ Tech Stack

### Backend
| Technology | Purpose |
|---|---|
| **Spring Boot** | Core framework for all microservices |
| **Spring Cloud Gateway** | API Gateway & request routing |
| **Spring Cloud Netflix Eureka** | Service discovery & registration |
| **Spring Cloud Config Server** | Centralized configuration management |
| **Spring AMQP / RabbitMQ** | Async messaging between services |
| **Spring Security + Keycloak** | Authentication & authorization (OAuth2 / JWT) |

### AI
| Technology | Purpose |
|---|---|
| **Google Gemini API** | Generates personalized fitness suggestions |

### Databases
| Technology | Used By |
|---|---|
| **PostgreSQL** | User Service — structured user profile data |
| **MongoDB** | Activity Service & AI Service — flexible document storage |

---

## 🗂️ Project Structure

```
ai-powered-gym-fitness-tracking-app/
├── api-gateway/               # Spring Cloud Gateway
├── user-service/              # User management + PostgreSQL
├── activity-service/          # Activity logging + MongoDB
├── ai-service/                # Gemini integration + MongoDB
├── eureka-server/             # Service discovery
└── config-server/             # Centralized config
```

---

## 🔄 Request Flow

```
Client (Web/Mobile)
    │
    ▼
API Gateway  ◄──── Keycloak (Auth Validation)
    │
    ├──► User Service ──► PostgreSQL
    │
    └──► Activity Service ──► MongoDB
              │
              │ (publishes event)
              ▼
           RabbitMQ Queue
              │
              ▼
          AI Service ──► Google Gemini API
              │
              ▼
           MongoDB (stores AI suggestions)
```

---

## ⚙️ Getting Started

### Prerequisites

Make sure the following are installed and running on your machine before starting the services:

| Requirement | Version | Notes |
|---|---|---|
| **Java** | 21 | [Download](https://www.oracle.com/java/technologies/downloads/#java21) |
| **IntelliJ IDEA** | Latest | Community or Ultimate |
| **PostgreSQL** | Any | Create a database for user-service |
| **MongoDB** | Any | Running locally on default port `27017` |
| **RabbitMQ** | Any | Running locally on default port `5672` |
| **Keycloak** | 23+ | Running locally, realm configured |
| **Google Gemini API Key** | — | [Get key](https://aistudio.google.com/app/apikey) |

---

### 1. Clone the Repository

```bash
git clone https://github.com/Pulkita-Rajain/AI-powered-gym-fitness-tracking-app.git
cd AI-powered-gym-fitness-tracking-app
```

---

### 2. Configure Application Properties

Set the following in each service's `application.yml` / `application.properties`:

**User Service** — PostgreSQL connection:
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/your_db_name
    username: your_pg_username
    password: your_pg_password
```

**Activity Service & AI Service** — MongoDB connection:
```yaml
spring:
  data:
    mongodb:
      uri: mongodb://localhost:27017/your_db_name
```

**AI Service** — Gemini API key:
```yaml
gemini:
  api:
    key: your_google_gemini_api_key
```

**All Services** — RabbitMQ:
```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: guest
    password: guest
```

**All Services** — Keycloak:
```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:9090/realms/your_realm_name
```

---

### 3. Start Services via IntelliJ Run Configurations

Open the project in IntelliJ IDEA and run each service **in this order**:

| Order | Service | Default Port |
|---|---|---|
| 1 | `config-server` | `8888` |
| 2 | `eureka-server` | `8761` |
| 3 | `user-service` | `8081` |
| 4 | `activity-service` | `8082` |
| 5 | `ai-service` | `8083` |
| 6 | `api-gateway` | `8080` |

> ⚠️ Always start **Config Server** and **Eureka Server** first. Other services depend on them at startup.

---

### 4. Verify Everything is Running

- **Eureka Dashboard** → http://localhost:8761 — all services should appear as registered
- **RabbitMQ Management UI** → http://localhost:15672 — (default login: `guest` / `guest`)
- **Keycloak Admin Console** → http://localhost:9090
- **API Gateway** → http://localhost:8080

---

## 🌐 Service Ports (Default)

| Service | Port |
|---|---|
| API Gateway | `8080` |
| Eureka Server | `8761` |
| Config Server | `8888` |
| User Service | `8081` |
| Activity Service | `8082` |
| AI Service | `8083` |
| Keycloak | `9090` |
| RabbitMQ Management UI | `15672` |

---

## 🗺️ Roadmap

- [x] User Service (PostgreSQL)
- [x] Activity Service (MongoDB)
- [x] AI Service with Google Gemini integration
- [x] API Gateway with Keycloak auth
- [x] Async messaging via RabbitMQ
- [x] Service discovery via Eureka
- [x] Centralized config via Config Server
- [ ] Frontend (Web — coming soon)
- [ ] Deployment (coming soon)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 👩‍💻 Author

**Pulkita Rajain**  
[GitHub](https://github.com/Pulkita-Rajain)
