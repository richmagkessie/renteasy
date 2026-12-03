# RentEasy — Business Model, Fees and Unit Economics

**Version:** 1.0 · 3 December 2026
**Status:** Proposal. The founder must confirm every amount before the pilot. Amounts marked *illustrative* are examples to show the method, not research.
**Related:** [Builder specification](RentEasy_Builder.md)

---

## 1. Fees (proposal)

### 1.1 Principles
1. **Browsing, live video tours and in-person visits are always free.** No viewing fees, ever.
2. **Tenants pay once, only when they get a home**, and the amount is shown on every listing before they book anything.
3. **The tenant fee is a fixed amount by rent band**, not a percentage of the advance, so it does not grow when a landlord asks for a long advance.
4. **Landlords pay only when RentEasy fills their unit.**
5. **No paid ranking.** Listings are never boosted for money; the feed order is about freshness and fit. Trust is the product.

### 1.2 Tenant move-in fee

Paid when the tenant reserves a unit (Phase 2 in-app; manually in the pilot).

| Monthly rent | Tenant move-in fee |
|---|---|
| Up to GHS 1,000 | GHS 300 |
| GHS 1,001 – 2,500 | GHS 600 |
| GHS 2,501 – 5,000 | GHS 1,000 |
| Above GHS 5,000 | GHS 1,500 |

The bands are stored in configuration (`[CONFIG]` in the builder spec) and can be changed after the pilot.

### 1.3 Landlord success fee

**50% of one month's rent**, payable within 7 days after the tenant moves in. Nothing is payable if RentEasy does not find a tenant.

### 1.4 Introduction protection (stops people going around RentEasy)

If a tenant who toured or visited a unit through RentEasy rents that unit **outside RentEasy within 90 days**, the landlord owes the success fee as if RentEasy had let it. This is written into the landlord agreement ([legal-drafts.md](legal-drafts.md), clause 8) and is the main protection against the landlord and tenant agreeing privately after a RentEasy tour.

Because the tenant fee is small compared with today's agent fee, the tenant has little reason to bypass RentEasy in the first place.

### 1.5 What the tenant saves (how to present it)

Show tenants a simple comparison on the listing and in marketing. The informal-market figures must come from the pilot survey (Section 6), not guesses.

| | Informal agent (typical) | RentEasy |
|---|---|---|
| Viewing fees | Charged per viewing, often several times | Free |
| Agent fee | Commonly about 10% of the advance paid | Fixed move-in fee (Section 1.2) |
| Example: GHS 900/month, 12-month advance paid informally | 10% × GHS 10,800 = **GHS 1,080** plus viewing fees | **GHS 300** |
| Example: same room, 6-month advance | 10% × GHS 5,400 = **GHS 540** plus viewing fees | **GHS 300** |

RentEasy listings default to an advance of 6 months or less (Rent Act, 1963 (Act 220)); see the builder spec, Section 17.

---

## 2. Refund rules (proposal)

### 2.1 Tenant move-in fee
| Situation | Refund |
|---|---|
| Landlord does not confirm within 24 hours, or declines | 100%, automatic |
| Landlord withdraws the unit before move-in | 100%, automatic |
| Tenant withdraws **before** the landlord confirms | 100% |
| Tenant withdraws **after** the landlord confirms | None |
| Unit materially differs from the listing at move-in (reported within 72 hours of move-in, checked against the dated listing media) | 100%, and RentEasy helps the tenant find another unit |
| Undisclosed serious defect found at move-in (no water supply, major leak, unsafe wiring) | 100% |

### 2.2 Landlord success fee
| Situation | Outcome |
|---|---|
| Tenant leaves within 30 days because the landlord broke the agreed terms | Fee not waived; landlord account reviewed |
| Tenant leaves within 30 days for reasons not caused by the landlord | 50% credit toward the next let of that unit |
| Tenant introduced by RentEasy rents outside RentEasy within 90 days | Full fee due (Section 1.4) |

---

## 3. Unit economics

### 3.1 Revenue per let

```
revenue_per_let = tenant_move_in_fee + 0.5 × monthly_rent
```

Example (GHS 900 chamber & hall): 300 + 450 = **GHS 750 per let**.

### 3.2 Costs

| Cost | Type | How to measure |
|---|---|---|
| Agent base pay | Fixed per agent per month | Payroll |
| Agent bonuses (per verified listing, per let) | Variable | Section 4 |
| Agent transport and data allowance | Fixed per agent per month | Expense claims |
| AI verification per listing | Variable | `shot_verifications.cost` (builder spec, Section 8.8) |
| Video tours | Variable, per minute | Video provider bill |
| WhatsApp and SMS | Variable, per message | Provider bill |
| Payment processing (Phase 2) | Variable, percentage of fees collected (MoMo processing is roughly 2%; confirm with Paystack) | Paystack statements |
| Reviewer time | Fixed (staff) | Payroll |
| Cloud, storage, maps | Mostly fixed in pilot | Provider bills |

### 3.3 Break-even per agent

```
contribution_per_let = revenue_per_let − let_bonus − variable_costs_per_let
lets_needed_per_agent_per_month = agent_monthly_cost / contribution_per_let
```

where `agent_monthly_cost` = base pay + allowances + listing bonuses + (that agent's share of reviewer and platform costs).

**Illustrative example only** (replace with real figures):
- Revenue per let: GHS 750
- Let bonus: GHS 100; other variable costs per let (AI on the listings it took to get one let, messages, video, payment fees): GHS 60
- Contribution per let: 750 − 100 − 60 = GHS 590
- If one agent costs GHS 4,000 per month in total, they need about **7 lets per month** to cover themselves.

The pilot must measure the real values of: listings captured per agent per month, lets per listing, days to let, and AI cost per listing.

### 3.4 Pilot targets that make the model work
- Each agent captures **at least 30 listings per month** after the first month.
- **At least 1 in 4 live listings is let within 30 days.**
- **At least 7 lets per agent per month** by the end of the pilot (or whatever Section 3.3 gives with real costs).

---

## 4. Agent pay plan (proposal)

RentEasy agents are employees, not commission-only brokers. Pay rewards accurate listings and real lets, and removes any reason to take cash on the side.

| Component | Rule | Amount |
|---|---|---|
| Base salary | Monthly, fixed | `[SET]` |
| Transport and data allowance | Monthly, fixed | `[SET]` |
| Listing bonus | Per listing that goes live, **only if** the agent's first-time AI pass rate that month is ≥ 80% | `[SET]` per listing |
| Let bonus | Per unit let through RentEasy | `[SET]` per let (e.g. GHS 100) |
| Quality bonus | Monthly, if tenant rating ≥ 4.5 and zero upheld reports | `[SET]` |
| Clawback | Listing found misrepresented, or defect hidden: listing bonus and let bonus for that listing returned | — |
| Dismissal | Taking money from a tenant or landlord directly, fake listings, or falsifying capture | — |

Agents must hold a valid licence from the Real Estate Agency Council before running tours or creating listings (builder spec, Section 17).

---

## 5. Later revenue (Phase 3, Ghana)
- **Developer lease-up packages:** filming and filling new-build units for developers, priced per unit filled.
- **Corporate relocation accounts:** companies (mining, banks, telecoms, NGOs) pay a monthly or per-placement fee for staff housing in Kumasi, Accra, Takoradi and Tamale.
- **Move-in services** (optional, from partners): cleaning, painting, internet installation, moving vans; RentEasy earns a referral fee. Never required.

No paid listing boosts (Section 1.1, principle 5).

---

## 6. Pilot survey (to replace assumptions with facts)

Ask every pilot tenant, at booking and after move-in:
1. How many rooms did you visit before RentEasy for this search?
2. How much did you pay in viewing fees in total?
3. What agent fee were you asked for (or did you pay) last time you rented?
4. How many months of advance did your last landlord ask for?
5. How many days did your last search take?

Ask every pilot landlord:
1. How long did your last empty room stay empty?
2. How did you find your last tenant, and what did it cost you?
3. Would you pay half a month's rent if we fill your room?

These answers become the "before and after" slide at AREF 2027.
