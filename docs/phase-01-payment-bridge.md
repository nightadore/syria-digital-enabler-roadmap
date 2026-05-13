# Phase 01 · Payment Bridge

**Timeline:** Month 1–2

## Objective

Bridge Syrian local payment rails (Syriatel Cash, Paymera QR) to USD-denominated virtual debit cards via Stripe Issuing, enabling Syrian developers and businesses to pay for global SaaS services.

## Prerequisites

- [ ] UAE entity (DMCC) incorporated and bank account opened
- [ ] Stripe Issuing account connected to UAE entity
- [ ] Paymera API access confirmed and terms agreed
- [ ] Syriatel Cash merchant onboarding completed
- [ ] Sanctions lawyer sign-off on business model

## Architecture

```
Syrian User
└──► Pays in SYP via Syriatel Cash or Paymera QR
    └──► Syrian Subsidiary backend
        ├── Validates payment via carrier API
        ├── Credits user wallet (internal ledger)
        └──► UAE Entity
            ├── Receives settlement (internal FX)
            └──► Stripe Issuing API
                └── Issues Virtual Debit Card (USD)
```

## Technical Components

| Component | Technology | Notes |
|-----------|-----------|-------|
| Wallet Ledger | Spring Boot + PostgreSQL | ACID transactions, full audit trail |
| FX Rate Service | Internal microservice | Locks rate at payment time, 7% spread |
| Payment Rail Adapters | Java interfaces | Abstract over Syriatel Cash & Paymera |
| Settlement Queue | Async message queue | Triggers UAE-side Stripe card issuance |
| Dashboard | Angular 21 | Top-up flow, card management, tx history |

## FX Strategy

- Lock FX rate at time of local payment (not settlement)
- Apply 5–8% spread to hedge SYP volatility
- Maintain USD float in UAE account for instant card issuance
- Settle Syrian subsidiary → UAE entity weekly in batches
- Cap per-user exposure to limit downside risk

## Key Risks

| Risk | Mitigation |
|------|-----------|
| SYP devalues between cash-in and settlement | Lock FX at payment time; 5–8% spread buffer |
| Spread too wide, users go elsewhere | Monitor informal rates; tighten as volume grows |
| Settlement delay | Maintain USD float; batch settle weekly |
| Syriatel Cash API downtime | Queue locally, process on reconnect |

## Success Metrics

- First 10 beta users onboarded (Month 2)
- First real transaction processed end-to-end
- <5 min from SYP cash-in to virtual card available
- Zero ledger discrepancies in first 30 days

## Deliverables

1. `WalletTransaction` entity and repository
2. `PaymentBridgeService` with FX locking logic
3. Syriatel Cash payment adapter
4. Paymera QR payment adapter
5. Stripe Issuing integration (card creation + funding)
6. Angular top-up and card management UI
7. Admin dashboard for transaction monitoring
