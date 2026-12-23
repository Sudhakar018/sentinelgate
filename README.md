# SentinelGate

**Enterprise Role-Based Access Control (RBAC), API Rate-Limiter & Threat Audit Platform**

SentinelGate is a layered backend security gateway built with Java and Spring Boot. It protects REST APIs against unauthorized privilege escalation, credential stuffing, and burst traffic abuse using stateless JWT authentication, fine-grained RBAC, a thread-safe Sliding Window rate limiter, and a 3NF SQL threat audit trail.

## Core Modules
- **Authentication & RBAC Engine:** Stateless JWT access/refresh token rotation, BCrypt password hashing, and annotation-driven role/permission enforcement.
- **Thread-Safe Rate Limiter:** Custom in-memory Sliding Window algorithm (`ConcurrentHashMap` + `Deque`) returning `HTTP 429 Too Many Requests` and auto-blocking IPs after repeated failed logins.
- **Threat Audit Persistence:** Normalized 3NF ANSI SQL schema with composite indexing on `(client_ip, timestamp)` for fast anomaly detection.
- **Live Admin Console:** HTML5/CSS3/JS monitoring dashboard to inspect blocked IPs and real-time security audit events.
- **Quality Assurance:** JUnit 5 + Mockito unit test suites and Apache JMeter load testing at 500 concurrent requests.

## Tech Stack
- **Backend:** Java 21, Spring Boot, Spring Security, JWT, BCrypt
- **Database:** ANSI SQL (3NF Relational Schema, Composite Indexes)
- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Testing & QA:** JUnit 5, Mockito, Apache JMeter

## SDLC Documentation
- [Phase 1: Software Requirements Specification](docs/01-requirements.md)
- [Phase 2: System Architecture & 3NF Schema](docs/02-architecture.md) *(Coming Day 2)*