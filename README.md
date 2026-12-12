<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
  <img alt="Campus Microservices — a university platform split into Spring Cloud services" src="docs/assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#services">Services</a> ·
  <a href="#running-it">Running it</a> ·
  <a href="#what-i-would-change">What I would change</a>
</p>

## Overview

Campus Microservices is the backend of a university management platform — courses, exams, planning, absences, enrolments and complaints — built as a set of independently deployable services behind a single gateway. It was a team project in the software-engineering track at ESPRIT; the Angular client lives in [campus-portal](https://github.com/Chouaibmoumnii/campus-portal).

The point of the exercise was the architecture: service discovery, an API gateway that is the only public entry point, token-based security at the edge, and one database per service.

## Architecture

```mermaid
flowchart LR
  C["Angular client<br/>campus-portal"] --> G["API Gateway<br/>Spring Cloud Gateway · :8081"]
  K["Keycloak<br/>OAuth2 / JWT"] -. "validates tokens" .- G
  G --> U["User service"]
  G --> CO["Course service"]
  G --> EX["Exam service"]
  G --> PL["Planning service"]
  G --> AB["Absence service"]
  G --> RE["Complaint service"]
  G --> IN["Enrolment service<br/>Node.js · Express"]
  E["Eureka<br/>service registry · :8761"]
  U & CO & EX & PL & AB & RE -. register .-> E
  AB & RE & U & EX --> MY[("MySQL")]
  CO & PL --> H2[("H2")]
  IN --> MO[("MongoDB")]
```

- **One entry point.** Clients only talk to the gateway; services are not exposed directly.
- **Discovery, not hard-coded hosts.** Services register with Eureka; the gateway can route by service id.
- **Security at the edge.** The gateway is secured with Keycloak (Spring Security adapter) and applies role-based rules, e.g. `admin` for user management.
- **Polyglot by necessity.** The enrolment service is a Node.js / MongoDB service, routed exactly like the Java ones.

## Services

| Service | Stack | Gateway target | Gateway path |
|---|---|---|---|
| `api-gateway` | Spring Cloud Gateway, Spring Security, Keycloak | :8081 (entry point) | — |
| `Discovery-service` | Spring Cloud Netflix Eureka server | 8761 | `/eureka/web` |
| `User-service` | Spring Boot, Spring Data JPA, MySQL | 8089 | `/user/**` |
| `Cours-service` | Spring Boot, Spring Data JPA / REST, H2 | 8087 | `/cours/**` |
| `Exam-service` | Spring Boot, Spring Data JPA, MySQL | 8090 | `/examen/**` |
| `Planification-service` | Spring Boot, Spring Data JPA, H2 | 8085 | `/planification/**` |
| `absence-service` | Spring Boot, Spring Data JPA, MySQL | 8084 | `/absences/**` |
| `Reclamation-service` | Spring Boot, Spring Data JPA, MySQL | 8086 | `/reclamation/**` |
| `Inscription-service` | Node.js, Express, Mongoose | 8083 | `/inscriptions/**` |

Each Java service follows the same layering: `Entity` → `Repository` → `Service` (interface + implementation) → REST controller.

## Running it

Requirements: JDK 17 (two services still target Java 8), Maven, Node.js, Docker.

```bash
# everything, with MySQL and MongoDB containers
docker compose up --build
```

Or service by service, starting with discovery and the gateway:

```bash
cd Discovery-service && ./mvnw spring-boot:run
cd api-gateway       && ./mvnw spring-boot:run
cd Cours-service     && ./mvnw spring-boot:run   # and so on
cd Inscription-service && npm install && node server.js
```

The gateway expects a Keycloak realm `ApiKeyCloak` on `http://localhost:8093`.

> [!NOTE]
> The credentials in `docker-compose.yml` and the `application.properties` files are local development defaults for disposable containers. Override them through environment variables for any real deployment.

## What I would change

This was a learning project; looking back, these are the next steps I would take:

- Align every service on one Spring Boot / Java version and a parent POM.
- Make each service's `server.port` match its gateway route (several still default to 8081 locally; Docker Compose maps them).
- Move configuration to Spring Cloud Config and secrets to environment variables.
- Route through Eureka service ids (`lb://…`) everywhere instead of fixed localhost URLs.
- Contract tests between the gateway and services, plus a CI pipeline building each module.
- Resilience patterns (timeouts, circuit breakers) and distributed tracing.

---

<sub>Team project · <a href="https://github.com/Chouaibmoumnii">Chouaib Moumni</a> and teammates.</sub>
