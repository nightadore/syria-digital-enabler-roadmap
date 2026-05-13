# Phase 03 · SMS / WhatsApp Gateway

**Timeline:** Month 5–6

## Objective

Build an SMS and WhatsApp messaging gateway with an abstraction layer that routes through Infobip initially, with a path to direct carrier interconnects (Syriatel, MTN Syria) as volume grows.

## Prerequisites

- [ ] Platform volume reaches ~50k msgs/month (justifies direct rates)
- [ ] Infobip account configured for +963 region
- [ ] WhatsApp Business API approved by Meta (~4 weeks)
- [ ] Virtual threads enabled (Java 21+ / Spring Boot 3.2+)

## Architecture

```
Application Layer
└──► OtpRouter (abstraction)
    ├──► InfobipProvider (priority 1 for +963)
    ├──► SyriatelDirectProvider (priority 2, when available)
    └──► MTNSyriaProvider (priority 3, fallback)

Each provider implements:
  - sendOtp(phoneE164, code)
  - supportsRegion(countryCode)
  - getPriority()
```

## Technical Components

| Component | Technology | Notes |
|-----------|-----------|-------|
| OTP Router | Spring Boot service | Priority-based provider routing |
| Provider Interface | Java interface | `OtpProvider` abstraction |
| Infobip Adapter | REST client | Primary for +963 initially |
| Carrier Direct | Custom integration | Syriatel/MTN when volume justifies |
| WhatsApp | Meta Business API | Template messages + OTP |
| Connection Pool | Virtual Threads | Handles 100k concurrent connections |
| Rate Limiting | Redis | Per-phone, per-IP throttling |

## Virtual Threads Strategy

Syrian carriers hold connections for 15–20 seconds. Traditional thread pools crash at ~200 concurrent requests. With Java 21 virtual threads:

- **With virtual threads:** 100,000 waiting connections on a single VPS
- **Without:** ~200 threads → server crash under Syrian carrier latency

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

## Provider Routing Logic

1. Filter providers by supported region (`+963` for Syria)
2. Sort by priority (lowest first)
3. Attempt delivery with first provider
4. On failure, cascade to next provider
5. Log all attempts for reliability metrics

## Key Risks

| Risk | Mitigation |
|------|-----------|
| Infobip rate limits | Pre-negotiate volume tiers; local queue smoothing |
| Carrier API undocumented | Build abstraction; fall back to Infobip only |
| WhatsApp template rejection | Submit templates early; have SMS fallback |
| Carrier latency spikes | Virtual threads + generous timeouts (20s) |

## Success Metrics

- OTP delivery rate >95% for +963 numbers
- Average delivery time <10 seconds
- Zero thread pool exhaustion incidents
- WhatsApp Business API approved and operational
- Cost per message decreasing as volume grows

## Deliverables

1. `OtpProvider` interface
2. `OtpRouter` service with priority-based routing
3. `InfobipProvider` implementation
4. `SyriatelDirectProvider` implementation (when ready)
5. WhatsApp Business API integration
6. Virtual thread configuration and connection pooling
7. SMS delivery analytics dashboard
8. Rate limiting per phone number and IP
