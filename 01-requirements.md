# Software Requirements Specification (SRS) — SentinelGate

## 1. Problem Statement
Modern enterprise REST APIs face persistent security risks including unauthorized privilege escalation, credential stuffing, and burst traffic abuse. SentinelGate solves this by acting as a layered backend security gateway that enforces fine-grained access control, throttles abusive traffic in real time, and logs structured security audit trails for monitoring.

## 2. User Roles & Personas
- **Standard User (`ROLE_USER`):** Registers, logs in, rotates refresh tokens, and accesses standard protected endpoints.
- **Security Admin (`ROLE_ADMIN`):** Has full user access plus administrative permissions to inspect audit logs, view IP reputation states, and unblock flagged IPs.

## 3. Functional Requirements

### FR-1: Authentication & Token Lifecycle
- **FR-1.1:** Hash all user passwords with BCrypt prior to database storage.
- **FR-1.2:** Issue stateless JWT Access Tokens (short-lived) and Refresh Tokens (long-lived) on valid login.
- **FR-1.3:** Enforce Refresh Token Rotation so each refresh request invalidates the previous token and issues a fresh pair.

### FR-2: Role-Based Access Control (RBAC)
- **FR-2.1:** Enforce custom annotation-driven role and permission checks on REST endpoints.
- **FR-2.2:** Return `HTTP 401 Unauthorized` for missing/expired/invalid tokens and `HTTP 403 Forbidden` for valid tokens lacking required permissions.

### FR-3: Sliding Window Rate Limiting & IP Auto-Blocking
- **FR-3.1:** Track per-client request timestamps in memory using a thread-safe `ConcurrentHashMap` and `Deque` Sliding Window algorithm.
- **FR-3.2:** Reject requests exceeding the configured `maxRequests` within `windowMillis` with `HTTP 429 Too Many Requests`.
- **FR-3.3:** Automatically block client IPs that exceed the failed login threshold and reject subsequent requests until unblocked or expired.

### FR-4: Threat Audit Persistence
- **FR-4.1:** Record authentication attempts, rate-limit violations, unauthorized access attempts, and IP blocks in a 3NF relational SQL schema.
- **FR-4.2:** Maintain an IP reputation table tracking failed login counts and active block states.

### FR-5: Live Admin Monitoring Console
- **FR-5.1:** Provide an HTML5/CSS3/JS dashboard displaying recent security audit events and currently blocked IPs via secured admin endpoints.
- **FR-5.2:** Allow admins to filter audit logs by IP/event type and manually unblock IPs.

## 4. Non-Functional Requirements
- **NFR-1 (Concurrency & Thread Safety):** Handle 500 concurrent requests under Apache JMeter load testing with zero race conditions or memory leaks.
- **NFR-2 (Query Performance):** Accelerate security anomaly detection lookups using composite indexing on `(client_ip, timestamp)`.
- **NFR-3 (Maintainability):** Follow layered Spring Boot architecture and SOLID OOP principles across Controller, Service, Security, and Repository layers.
- **NFR-4 (Testability):** Validate token expiration, refresh rotation, IP auto-blocking, and RBAC boundaries through automated JUnit 5 and Mockito tests.