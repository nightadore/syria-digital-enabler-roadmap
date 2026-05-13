# Technology Stack

## Overview

The stack is optimized for three constraints unique to the Syrian market:
1. **Network unreliability** — must work during partitions
2. **Carrier latency** — 15–20 second connection holds are normal
3. **Regulatory complexity** — dual-jurisdiction (UAE + Syria)

## Stack Summary

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Identity | Supabase Auth + Spring Boot JWT bridge | Global standard; business logic stays in Java |
| Primary MFA | Passkeys (FIDO2) → TOTP fallback | Zero network dependency; phishing-resistant |
| Email | Brevo (transactional + marketing) | Low MENA compliance friction; SMTP + API; EU data residency |
| SMS | OtpProvider abstraction → Infobip (Phase 3) | Infobip covers +963; swap without touching business logic |
| Payments | Paymera / Syriatel Cash → internal ledger → Stripe Issuing | The bridge no one else has built |
| Backend | Spring Boot 3.2+ with Virtual Threads | Handles 20s carrier latency without thread exhaustion |
| Frontend | Angular 21 | Existing stack; no migration needed |
| Database | PostgreSQL (primary) + Redis (ephemeral) | ACID for ledger; Redis for rate limits |
| Edge / Offline | Damascus/Beirut node + partition token logic | Survives February-2026-style outages |
| Hosting | AWS Bahrain (me-south-1) + Lebanon VPS | Lowest latency; regional redundancy |
| Corporate | DMCC (UAE) + Syrian subsidiary | USD settlement + local carrier access |

## Backend: Spring Boot 3.2+ with Virtual Threads

### Why Virtual Threads?

Syrian carriers hold HTTP connections for 15–20 seconds during SMS delivery. Traditional thread pools (200 threads) crash under this load. Java 21 virtual threads handle 100,000+ concurrent connections on a single VPS.

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

### Key Dependencies

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2+</version>
</parent>

<dependencies>
    <dependency>spring-boot-starter-web</dependency>
    <dependency>spring-boot-starter-data-jpa</dependency>
    <dependency>spring-boot-starter-security</dependency>
    <dependency>spring-boot-starter-data-redis</dependency>
    <dependency>spring-boot-starter-actuator</dependency>
</dependencies>
```

## Database: PostgreSQL + Redis

### PostgreSQL (Primary)
- **Purpose:** Financial ledger, user accounts, audit trail
- **Why:** ACID compliance mandatory for financial transactions
- **Deployment:** AWS RDS (me-south-1) with read replicas

### Redis (Ephemeral)
- **Purpose:** Rate limiting, session cache, partition state
- **Why:** Sub-millisecond reads for auth rate checks
- **Deployment:** AWS ElastiCache or self-hosted on edge node

## Frontend: Angular 21

- Existing team expertise — no migration cost
- Progressive Web App (PWA) for offline capability
- Key views: top-up flow, card management, transaction history, auth enrollment

## Hosting Architecture

```
AWS Bahrain (me-south-1) — Primary
├── Spring Boot application (ECS or EC2)
├── PostgreSQL (RDS)
├── Redis (ElastiCache)
└── S3 + CloudFront (static assets)

Lebanon VPS — Edge / Failover
├── EdgeAuthService (partition mode)
├── Local credential cache (PostgreSQL)
├── Transaction queue (local persistence)
└── Health check → AWS connectivity monitor

Damascus Node (future)
├── Carrier interconnect point
├── Local cache sync
└── Lowest latency for Syrian users
```

## External Services

| Service | Provider | Purpose |
|---------|----------|---------|
| Auth | Supabase | User management, JWT issuance |
| Payments | Stripe Issuing | Virtual card creation and funding |
| SMS | Infobip | OTP delivery for +963 |
| Email | Brevo | Transactional and marketing emails |
| WhatsApp | Meta Business API | Business messaging channel |
| Monitoring | AWS CloudWatch + custom | System health, transaction metrics |

## Security Considerations

- All inter-service communication over TLS 1.3
- JWT tokens with short expiry (15 min access, 7 day refresh)
- Edge signing keys rotated monthly
- All financial operations require re-authentication
- SDN list screening on all user onboarding
- Rate limiting on all public endpoints (Redis-backed)
- Audit log for all state-changing operations
