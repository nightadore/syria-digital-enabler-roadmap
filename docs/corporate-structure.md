# Corporate Structure: The Dubai–Damascus Corridor

## Overview

The dual-entity structure is standard international business architecture for emerging markets. Each entity has a distinct, legitimate role enabling USD settlement and local operations.

## Entity Map

```
UAE Entity (DMCC or ADGM Free Zone)
│
├── Holds Stripe / Adyen / Checkout.com merchant account
├── Issues Virtual Debit Cards (USD-denominated)
├── Receives international wire transfers
├── Signs contracts with Infobip, AWS, global vendors
└── Settles USD costs for SMS/email credits

Syrian Subsidiary ← owns local relationships
│
├── Carrier interconnects: Syriatel, MTN Syria
├── Paymera & Syriatel Cash "cash-in" processing
├── Local employment (developer team)
├── Damascus/Beirut edge node hosting
└── SYP collection → internal FX → UAE settlement
```

## Entity Options

| Entity type | Setup time | Banking access | Best for |
|-------------|-----------|----------------|----------|
| DMCC Free Zone LLC | 4–6 weeks | Emirates NBD, Mashreq | Tech/SaaS companies, commodities |
| ADGM (Abu Dhabi) | 6–8 weeks | ADCB, FAB | Fintech, financial services |
| Mainland UAE LLC | 3–4 weeks | Widest access | If you need physical presence |

## Recommendation: DMCC

- Best fit for tech/SaaS business model
- 4–6 week setup timeline
- Emirates NBD or Mashreq for banking
- Well-understood by global payment processors (Stripe, Adyen)

## Setup Checklist

### Week 1
- [ ] Engage UAE business setup agent (specializing in DMCC)
- [ ] Brief sanctions lawyer on business model
- [ ] Prepare required documents (passport, business plan, proof of address)

### Week 2–4
- [ ] DMCC application submitted
- [ ] Trade license category selected (Technology / IT Services)
- [ ] Flexi-desk or office space booked
- [ ] Visa application initiated (if required)

### Week 4–6
- [ ] DMCC license issued
- [ ] Corporate bank account application (Emirates NBD / Mashreq)
- [ ] Stripe account application with UAE entity details
- [ ] Corporate signatory documentation completed

### Week 6–8
- [ ] Bank account active
- [ ] Stripe Issuing enabled
- [ ] First test transaction through the pipeline
- [ ] Syrian subsidiary formally linked (intercompany agreement)

## Banking Considerations

- **Target banks:** Emirates NBD, Mashreq (DMCC); ADCB, FAB (ADGM)
- **Risk:** KYC may flag Syrian subsidiary link
- **Mitigation:** Use experienced setup agent; prepare clear business case; emphasize post-sanctions legitimacy
- **Alternative:** If primary bank rejects, specialist banks (Mashreq International) have MENA expertise

## Intercompany Flow

```
SYP collected (Syria) 
  → Internal FX conversion (locked rate + spread)
    → USD credited to UAE entity
      → Used for: Stripe funding, vendor payments, operating costs
```

## Legal Requirements

- Intercompany service agreement between UAE entity and Syrian subsidiary
- Transfer pricing documentation (arm's length)
- UAE corporate tax compliance (9% on profits >AED 375k)
- Syrian tax obligations for local subsidiary
- Anti-money laundering (AML) procedures documented
- Know Your Customer (KYC) for all users of payment bridge
