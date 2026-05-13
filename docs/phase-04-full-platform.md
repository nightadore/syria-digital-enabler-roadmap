# Phase 04 · Full Platform & Regional Expansion

**Timeline:** Month 6+

## Objective

Consolidate all components into a unified platform and expand to regional Levant markets (Iraq, Lebanon, Libya) that share similar payment and communication infrastructure gaps.

## Prerequisites

- [ ] Phase 1–3 operational and generating revenue
- [ ] Carrier agreements locked in for Syria
- [ ] UAE entity financially stable with positive cash flow
- [ ] Regional market research completed

## Full Stack Summary

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Identity | Supabase Auth + Spring Boot JWT bridge | Global standard; business logic stays in Java |
| Primary MFA | Passkeys (FIDO2) → TOTP fallback | Zero network dependency; phishing-resistant |
| Email | Brevo (transactional + marketing) | Low MENA compliance friction; SMTP + API |
| SMS | OtpProvider abstraction → Infobip / Direct | Swap providers without touching business logic |
| Payments | Paymera / Syriatel Cash → ledger → Stripe Issuing | The bridge no one else has built |
| Backend | Spring Boot 3.2+ with Virtual Threads | Handles carrier latency without thread exhaustion |
| Frontend | Angular 21 | Existing stack; no migration needed |
| Database | PostgreSQL (primary) + Redis (ephemeral) | ACID for ledger; Redis for rate limits |
| Edge / Offline | Damascus/Beirut node + partition tokens | Survives infrastructure outages |
| Hosting | AWS Bahrain (me-south-1) + Lebanon VPS | Lowest latency; regional redundancy |
| Corporate | DMCC (UAE) + Syrian subsidiary | USD settlement + local carrier access |

## Regional Expansion Strategy

### Target Markets

| Market | Payment Gap | SMS Gap | Priority |
|--------|-----------|---------|----------|
| Iraq | Limited international card access | Unreliable OTP delivery | High |
| Lebanon | Banking crisis, USD access | Infrastructure instability | High |
| Libya | Fragmented payment systems | Limited carrier coverage | Medium |

### Expansion Playbook

1. Identify local payment rail equivalent (like Paymera in Syria)
2. Establish carrier relationships for SMS delivery
3. Deploy edge node in-country or nearby
4. Adapt FX service for local currency
5. Onboard initial users through developer communities

## Growth Targets

| Metric | Month 6 | Month 12 | Month 18 |
|--------|---------|----------|----------|
| Active users (Syria) | 100 | 1,000 | 5,000 |
| Monthly transactions | 500 | 5,000 | 25,000 |
| SMS messages/month | 50k | 200k | 1M |
| Markets active | 1 (Syria) | 2 | 3–4 |
| Monthly revenue | $5k | $50k | $200k+ |

## Positioning

**"The Infobip of the Levant"** — a unified identity, communication, and payment gateway purpose-built for markets that global providers haven't yet reached.

## Key Activities

- Lock in mid-size Syrian bank and corporate accounts
- Negotiate volume-based carrier rates across multiple markets
- Build partner channel (agencies, dev shops reselling the platform)
- Explore B2B API offering (auth + payments + messaging as a service)
- Consider Series A fundraising for regional scale

## Deliverables

1. Multi-tenant platform architecture
2. Regional carrier integration framework
3. Multi-currency FX engine
4. Partner/reseller portal
5. Enterprise API documentation
6. Regional compliance framework (per-market)
7. Investor materials and growth metrics dashboard
