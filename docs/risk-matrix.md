# Risk Matrix

## Summary

| Risk | Level | Mitigation |
|------|-------|-----------|
| Infrastructure outage (repeat of Feb 2026) | **High** | Edge node in Beirut/Amman; offline partition tokens; async queue |
| SYP hyperinflation wipes FX buffer | **High** | 7–10% spread; weekly USD settlement; exposure caps per user |
| Twilio/Stripe enters Syria before moat is established | **Medium** | Lock in carrier agreements and customers in next 12 months |
| UAE banking KYC rejects Syrian subsidiary link | **Medium** | Engage specialist bank (Mashreq, ADCB); use experienced setup agent |
| Brain drain — devs take Gulf salary offers | **Medium** | Equity, remote-first policy, mission framing; partner with diaspora |
| Residual OFAC SDN list exposure | **Low** | Sanctions lawyer review; screen all counterparties against current SDN list |
| Paymera API is immature / undocumented | **Low** | Build abstraction layer; fall back to Syriatel Cash only initially |

---

## Detailed Risk Analysis

### HIGH: Infrastructure Outage

**Context:** The February 2026 cyberattack reduced Syrian internet by 75%. This is not hypothetical — it happened.

**Impact:** Users cannot authenticate, complete payments, or receive OTPs.

**Mitigations:**
- Edge nodes in Beirut and/or Amman (outside Syrian infrastructure)
- Offline partition tokens allow read-only access during outage
- Async transaction queues process on reconnect
- Multiple carrier paths (Syriatel + MTN + Infobip international)

**Residual risk:** Extended outages (>24 hours) may require manual intervention for pending transactions.

---

### HIGH: SYP Hyperinflation

**Context:** The Syrian Pound has experienced significant volatility. A rapid devaluation between cash-in and USD settlement could eliminate margins.

**Impact:** Revenue loss; potential inability to fund virtual cards.

**Mitigations:**
- Lock FX rate at moment of payment (not settlement)
- Apply 7–10% spread as buffer
- Settle weekly to minimize exposure window
- Per-user exposure caps (e.g., max $500 equivalent outstanding)
- Maintain USD float in UAE account for instant settlement
- Circuit breaker: pause new top-ups if SYP moves >5% in 24 hours

---

### MEDIUM: Twilio/Stripe Enters Syria

**Context:** These companies are aware of sanctions changes. Their legal teams are reviewing. Estimate 12–18 months before they can operationalize.

**Impact:** Loss of competitive advantage if first-mover moat not established.

**Mitigations:**
- Lock in exclusive or preferential carrier agreements within 12 months
- Build customer base and switching costs (wallet balances, transaction history)
- Offer features global players won't (offline resilience, local payment rails)
- Position for acquisition or partnership rather than direct competition

---

### MEDIUM: UAE Banking KYC Rejection

**Context:** Banks may be cautious about UAE entities with Syrian subsidiary links, even post-sanctions.

**Impact:** Cannot open bank account → cannot operate payment bridge.

**Mitigations:**
- Use experienced UAE setup agent with MENA fintech track record
- Prepare comprehensive business plan and compliance documentation
- Target banks with existing MENA emerging market clients (Mashreq, ADCB)
- Have backup bank options identified before primary application
- Consider ADGM as alternative if DMCC banking proves difficult

---

### MEDIUM: Brain Drain

**Context:** Gulf salary offers are significantly higher than Syrian market rates. Key developers may leave.

**Impact:** Loss of institutional knowledge; development delays.

**Mitigations:**
- Equity/token compensation for key team members
- Remote-first policy (work from anywhere)
- Mission-driven framing (building Syrian digital infrastructure)
- Partner with Syrian diaspora developers (already in Gulf but want to contribute)
- Document everything; reduce bus factor through good architecture

---

### LOW: Residual OFAC SDN List Exposure

**Context:** While broad Syria sanctions are lifted, individual SDN designations remain.

**Impact:** Inadvertent transaction with designated person → legal liability.

**Mitigations:**
- Screen all users and counterparties against current OFAC SDN list
- Automated screening at onboarding and periodically
- Sanctions-qualified lawyer on retainer for edge cases
- Clear terms of service excluding designated persons
- Transaction monitoring for suspicious patterns

---

### LOW: Paymera API Immaturity

**Context:** Paymera is newly launched. API documentation may be incomplete or unstable.

**Impact:** Integration delays; unreliable payment processing.

**Mitigations:**
- Build abstraction layer (`PaymentRail` interface) from day one
- Start with Syriatel Cash only if Paymera is not ready
- Maintain direct relationship with Paymera engineering team
- Queue-based architecture handles API downtime gracefully
- Fall back to manual reconciliation if API is unreliable initially
