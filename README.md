# Evlink Payment Core: System Architecture

[![Uptime](https://img.shields.io/badge/Uptime-99.99%25-brightgreen)](https://shields.io/)
[![Latency](https://img.shields.io/badge/Latency-%3C50ms-blue)](https://shields.io/)
[![Stage](https://img.shields.io/badge/Stage-Production-orange)](https://shields.io/)

### Architecture Overview
The Evlink Payment Core is engineered as a high-throughput, distributed financial switch. The system utilizes a decoupled hub-and-spoke architecture, where a Next.js 16/React 19 frontend interacts with a containerized Laravel 12 (PHP 8.2) API layer. Identity is delegated to Clerk (OIDC), ensuring a zero-trust security model from the edge.

```mermaid
sequenceDiagram
    participant U as User Agent
    participant F as Next.js Edge
    participant A as Clerk Identity
    participant B as Laravel API
    participant Q as Redis Queue
    participant W as Worker Node
    participant D as Database

    U->>F: HTTPS Request
    A->>F: JWT Provisioning
    F->>B: Authorized API Call (JWT)
    B->>B: Verify Auth & Signature
    B->>D: Atomic Ledger Transaction
    B->>Q: Dispatch Notification Job
    Q->>W: Process Async Job
    W->>D: Update Analytics/Audit
    B-->>F: JSON Payload (200 OK)
    F-->>U: DOM Hydration
```

### Key Engineering Decisions
*   **Clerk Delegation**: Outsourcing identity management eliminates the attack surface of local credential storage while providing robust MFA and JWT rotation via OIDC.
*   **Decoupled Workflows**: Critical financial operations are executed atomically, while peripheral concerns (Notifications, Analytics) are offloaded to Redis-backed queues to maintain <50ms response times.
*   **Transaction PIN Layer**: A proprietary middleware provides a high-assurance barrier for all debit operations, mitigating session hijacking risks through secondary 2FA.
*   **Relational Integrity**: MariaDB/PostgreSQL storage ensures ACID compliance for the core ledger, preventing double-spending and state drift across concurrent sessions.

### Performance Constraints
*   **Database Contention**: The primary relational instance remains the single point of serialization. Current engineering targets horizontal read-scalability through RDS replica sets.
*   **Worker Saturation**: Massive notification bursts can saturate worker nodes; auto-scaling triggers are required to mitigate latent job execution during peak transaction volume.
*   **Upstream Latency**: Dependency on third-party payment gateway connectivity introduces variable p99 response times outside of internal control.

### Security Posture
*   **Zero-Trust Identity**: Every request is validated against Clerk's OIDC layer; the API maintains a strictly stateless security context.
*   **HMAC Webhook Verification**: All signals from external providers are verified via cryptographic SHA-256 signatures to prevent injection or replay attacks.
*   **Immutable Auditing**: Every state-changing operation is captured in a tamper-evident audit log with comprehensive telemetry for forensic review.

---
*Confidential - Senior Systems Architect Technical Brief*
