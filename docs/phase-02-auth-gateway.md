# Phase 02 · Auth Gateway & Offline Resilience

**Timeline:** Month 3–4

## Objective

Build a partition-tolerant authentication layer that survives Syrian infrastructure outages (like the February 2026 cyberattack that reduced internet by 75%), using edge nodes with offline credential verification and short-lived partition tokens.

## Prerequisites

- [ ] Phase 1 payment bridge operational
- [ ] Edge node provisioned (Damascus or Beirut)
- [ ] Supabase project configured
- [ ] Redis instance deployed for rate limiting

## Architecture

```
Normal Mode:
  User → Edge Node → Supabase Auth (global)
                   → Spring Boot JWT bridge
                   → Full access granted

Partition Mode (internet down):
  User → Edge Node → Local Credential Cache (bcrypt)
                   → Partition Token (15 min, read-only)
                   → Limited access until connectivity restored

On Heal:
  Edge Node → Replay audit log to global
            → Check for brute-force during partition
            → Lock accounts if threshold exceeded
```

## Technical Components

| Component | Technology | Notes |
|-----------|-----------|-------|
| Global Auth | Supabase Auth | Standard JWT-based auth |
| JWT Bridge | Spring Security | Business logic in Java |
| Edge Auth | Spring Boot service | Runs on Damascus/Beirut node |
| Credential Cache | Local PostgreSQL | bcrypt hashes, synced periodically |
| Partition Tokens | Custom JWT | 15 min TTL, read-only scope |
| Rate Limiting | Redis | All auth endpoints |
| Health Check | Periodic ping | Detects partition state |

## MFA Priority

| Priority | Method | Network Dependency | Rationale |
|----------|--------|-------------------|-----------|
| 1st | Passkeys / FIDO2 | None | Works via device biometrics, phishing-resistant |
| 2nd | TOTP (Authenticator app) | None | Fully offline capable |
| 3rd | Email OTP | Email delivery | Survives if local mail server exists |
| 4th | SMS OTP | Carrier network | Unreliable in Syria; use Infobip for +963 |

## Partition Token Rules

- Maximum TTL: 15 minutes
- Scope: `read_only` (no writes during partition)
- Signed with edge-specific key (not global key)
- All issued tokens logged for post-heal audit
- Brute-force detection applied retroactively on heal

## Key Risks

| Risk | Mitigation |
|------|-----------|
| Credential cache out of sync | Sync every 5 min when connected; reject unknown users in partition |
| Brute-force during partition | Aggregate attempts post-heal; lock if threshold exceeded |
| Partition token replayed after heal | Short TTL + token revocation list synced on heal |
| Edge node compromised | Separate signing keys; minimal data cached |

## Success Metrics

- Auth works within 2 seconds during partition
- Zero false lockouts during normal operation
- Successful partition → heal → sync cycle tested
- Passkey enrollment available for all users
- <1% auth failure rate under normal conditions

## Deliverables

1. `EdgeAuthService` with partition detection
2. `PartitionTokenService` with short-lived JWT issuance
3. `LocalCredentialCache` with periodic sync
4. Partition heal event handler with audit replay
5. Supabase + Spring Security JWT bridge
6. Passkey / TOTP enrollment flows (Angular)
7. Redis rate limiting on all auth endpoints
8. Health check monitoring dashboard
