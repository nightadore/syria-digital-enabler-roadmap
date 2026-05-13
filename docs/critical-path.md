# Critical Path to Revenue

> **Key Insight:** The critical path is not technical. It is legal and banking. You can write code in parallel. You cannot get a UAE bank account faster than the process allows. **Start the corporate setup this week.**

---

## Timeline Overview

```
Week 1─2 ████░░░░░░░░░░░░░░░░░░░░  Legal & Corporate
Week 2─6 ░░██████████░░░░░░░░░░░░░  Engineering (Phase 1)
Month 2  ░░░░░░░░████░░░░░░░░░░░░░  Legal & Banking
Month 3─4 ░░░░░░░░░░░░████████░░░░░  Engineering (Phase 2)
Month 5─6 ░░░░░░░░░░░░░░░░░░██████░  Engineering (Phase 3)
Month 6+  ░░░░░░░░░░░░░░░░░░░░░░███  Growth & Expansion
```

---

## Week 1–2 · Legal & Corporate

**Goal:** Initiate all time-gated processes immediately.

| Task | Owner | Dependency |
|------|-------|-----------|
| Engage UAE setup agent (DMCC specialist) | Founder | None — do this first |
| Brief sanctions lawyer on business model | Founder | None |
| Confirm Paymera API availability and terms | Tech lead | Paymera contact |
| Begin Syriatel Cash merchant onboarding inquiry | Ops | Syriatel contact |

**Deliverable:** DMCC application submitted; legal review initiated.

---

## Week 2–6 · Engineering (Phase 1)

**Goal:** Build payment bridge MVP against test APIs while legal processes run.

| Task | Owner | Dependency |
|------|-------|-----------|
| Internal wallet ledger (Spring Boot + PostgreSQL) | Backend dev | None |
| FX rate service with 7% buffer logic | Backend dev | None |
| Stripe Issuing integration (UAE test account) | Backend dev | Stripe test keys |
| Payment rail adapters (Syriatel Cash, Paymera) | Backend dev | API documentation |
| Angular dashboard: top-up → virtual card flow | Frontend dev | API contracts |

**Deliverable:** End-to-end flow working in test environment.

---

## Month 2 · Legal & Banking

**Goal:** UAE entity live and connected to real payment rails.

| Task | Owner | Dependency |
|------|-------|-----------|
| UAE entity active (DMCC license issued) | Setup agent | Application from Week 1 |
| Open business bank account | Setup agent | Entity active |
| Connect Stripe to UAE entity | Tech lead | Bank account open |
| First real Paymera / Syriatel Cash transaction | Full team | All above |
| Onboard first 10 beta users | Growth | Working system |

**Deliverable:** First real money flowing through the system. Revenue starts.

---

## Month 3–4 · Engineering (Phase 2)

**Goal:** Auth gateway with offline resilience — the infrastructure layer.

| Task | Owner | Dependency |
|------|-------|-----------|
| Edge node provisioned (Beirut or Lebanon VPS) | DevOps | Hosting contract |
| Supabase + Spring Security JWT bridge | Backend dev | Supabase project |
| Passkey / TOTP enrollment flow | Full stack | Auth system ready |
| Edge node partition token logic | Backend dev | Edge node live |
| Redis rate limiting on all auth endpoints | Backend dev | Redis deployed |

**Deliverable:** Users can authenticate even during Syrian internet outages.

---

## Month 5–6 · Engineering (Phase 3)

**Goal:** SMS/WhatsApp gateway — build when volume justifies it.

| Task | Owner | Dependency |
|------|-------|-----------|
| OtpProvider abstraction live | Backend dev | None |
| Infobip integration (upstream provider) | Backend dev | Infobip account |
| Direct Syriatel carrier interconnect negotiations | Ops/Founder | Volume data |
| WhatsApp Business API onboarding | Growth | Meta approval (~4 wks) |
| Virtual thread configuration and load testing | DevOps | Java 21 environment |

**Deliverable:** OTP delivery working for +963 numbers via Infobip, with path to direct carrier.

---

## Month 6+ · Growth

**Goal:** Regional expansion and market positioning.

| Task | Owner | Dependency |
|------|-------|-----------|
| Expand to Iraq / Lebanon / Libya | Full team | Operational Syria platform |
| Position as "the Infobip of the Levant" | Founder | Market traction |
| Mid-size Syrian bank / corporate accounts | Sales | Product maturity |
| Partner channel development | Growth | API documentation |
| Series A preparation (if applicable) | Founder | Revenue metrics |

**Deliverable:** Multi-market platform with growing revenue.

---

## Parallel Tracks

```
LEGAL TRACK (blocking):     Entity → Bank → Stripe → Live
ENGINEERING TRACK (parallel): MVP → Test → Integrate → Ship

These run in PARALLEL. Do not wait for legal to start coding.
The legal track determines when you can go live.
The engineering track determines what you ship when you can.
```

---

## Decision Gates

| Gate | Criteria | Go/No-Go Decision |
|------|----------|-------------------|
| G1: Build? | Sanctions lawyer confirms permissibility | If no → stop |
| G2: Launch? | UAE bank account open + Stripe connected | If no → wait |
| G3: Scale? | 10 beta users successful, zero ledger errors | If no → fix bugs |
| G4: Expand? | Positive unit economics in Syria | If no → optimize |
