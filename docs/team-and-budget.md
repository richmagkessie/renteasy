# RentEasy — Team, Budget and Timeline to AREF 2027

**Version:** 1.0 · 3 December 2026
**Status:** Planning template. Amounts are `[QUOTE]` until real quotes and salaries are collected; do not present them as estimates until filled in.
**Related:** [Builder specification](RentEasy_Builder.md) · [Business model](business-model.md)

---

## 1. Team

### 1.1 Roles for Phase 0 and Phase 1 (to the pilot)

| Role | Count | Type | Responsibilities | When |
|---|---|---|---|---|
| Founder / CEO | 1 | Full-time | Landlord and agent recruitment, partnerships (REAC, Rent Control, developers), fundraising, the AREF pitch, final product decisions (builder spec, Section 21) | Now |
| Tech lead (full-stack, mobile experience) | 1 | Full-time | Architecture, backend, verification pipeline, code review, provider choices | Week 1 |
| Mobile developer (React Native) | 1 | Full-time | Tenant and agent apps, camera and on-device checks, offline uploads | Week 3 |
| Backend / web developer | 1 | Full-time or contract | API, admin console, messaging, integrations | Week 4 |
| Product designer | 1 | Part-time contract | Remaining screens (agent Today, New property, admin review queue, map), design system, usability tests with tenants and agents | Weeks 1–10 |
| QA tester | 1 | Part-time | Device lab testing, field tests, acceptance criteria | Week 10 |
| Ops lead (Kumasi) | 1 | Full-time | Hires and manages agents, landlord relations, reports and disputes, availability checks | Week 6 |
| Reviewer | 1 | Full-time (can be the Ops lead at first) | Reviews every listing before it goes live | Week 10 |
| Field agents | 3–5 | Full-time employees | Signing landlords, filming, live tours, visits | Weeks 8–12 (first 2 help with field tests) |
| Lawyer | — | Retainer | Legal drafts, company and licensing, data protection registration | Week 1 |
| Accountant | — | Part-time | Payroll, tax, MoMo and bank records | Week 6 |

### 1.2 If budget is tight
- The tech lead and one mobile developer can build Phase 1 alone if the scope is held to the acceptance criteria (builder spec, Section 19); expect the timeline to stretch by about 4–6 weeks.
- The founder can act as Ops lead and reviewer during the pilot.
- Start the **low-tech pilot** (Section 4) before any developer is hired.

---

## 2. Budget template

Fill in amounts from real quotes. Keep the quantity column; it is what changes when the pilot grows.

### 2.1 One-off costs

| Item | Qty | Unit cost (GHS) | Total (GHS) | Notes |
|---|---|---|---|---|
| Company registration and setup | 1 | `[QUOTE]` | | Office of the Registrar of Companies |
| Data Protection Commission registration | 1 | `[QUOTE]` | | Required before collecting personal data |
| Lawyer: review of legal drafts | 1 | `[QUOTE]` | | docs/legal-drafts.md |
| Trademark search and registration ("RentEasy") | 1 | `[QUOTE]` | | Check the name is available in Ghana first |
| Agent phones (mid-range Android with good camera and gyroscope) | 5 | `[QUOTE]` | | One enrolled device per agent |
| Phone accessories (gimbal or grip, power bank, clip-on light) | 5 | `[QUOTE]` | | Steadier, brighter shots pass AI checks first time |
| Test devices for device lab | 4 | `[QUOTE]` | | 3 Android, 1 iPhone |
| Apple and Google developer accounts | 1 each | `[QUOTE]` | | |
| Design work (contract) | 1 | `[QUOTE]` | | |
| Brand: logo, agent ID cards, branded shirts | 1 | `[QUOTE]` | | Agents must be recognisable at visits |

### 2.2 Monthly costs (pilot)

| Item | Qty | Unit cost (GHS/month) | Total (GHS/month) | Notes |
|---|---|---|---|---|
| Developer salaries / contracts | `[N]` | `[QUOTE]` | | |
| Ops lead | 1 | `[SET]` | | |
| Field agents: base pay | 3–5 | `[SET]` | | business-model.md, Section 4 |
| Field agents: transport and data allowance | 3–5 | `[SET]` | | |
| Field agents: bonuses | variable | — | | Depends on listings and lets |
| Cloud hosting, database, storage, CDN | 1 | `[QUOTE]` | | Builder spec, Section 13.1 |
| Video processing and streaming | usage | `[QUOTE]` | | Grows with listings and views |
| Live video tours | per minute | `[QUOTE]` | | |
| AI verification | per listing | `[MEASURE]` | | Builder spec, Section 8.8 |
| WhatsApp Business messages | per message | `[QUOTE]` | | Utility and marketing rates differ |
| SMS (OTP and fallback) | per message | `[QUOTE]` | | |
| Maps | usage | `[QUOTE]` | | Free tier may cover the pilot |
| Error monitoring and analytics | 1 | `[QUOTE]` | | Free tiers may cover the pilot |
| Accountant | 1 | `[QUOTE]` | | |
| Marketing in pilot areas (flyers at KNUST, campus radio, WhatsApp status ads, TikTok/Instagram) | — | `[SET]` | | |

### 2.3 AREF 2027 costs

| Item | Qty | Unit cost (GHS) | Total (GHS) | Notes |
|---|---|---|---|---|
| Tickets | `[N]` | `[QUOTE]` | | AREF "Prime" tickets |
| Exhibition booth | 1 | `[QUOTE]` | | Ask organisers for the partner brochure |
| Booth build: screens, phones for demo, banner | 1 | `[QUOTE]` | | |
| Printed one-pagers | `[N]` | `[QUOTE]` | | For regulators, developers, investors |
| Travel and accommodation | `[N]` | `[QUOTE]` | | Once the city is announced |

---

## 3. Timeline to AREF 2027

The AREF 2027 date and city are not yet published (checked 3 December 2026). **Action now:** contact the organisers (details on africarealestatefestival.com) for the date, and ask whether there is a proptech, startup or pitch slot and how to apply.

Plan backwards from the conference date (`C`):

| When | Milestone |
|---|---|
| Now → C − 9 months | Low-tech pilot (Section 4); company and DPC registration; lawyer reviews drafts; hire tech lead |
| C − 9 → C − 8.5 months | Builder spec Phase 0: foundations, WhatsApp template approval, provider decisions |
| C − 8.5 → C − 6 months | Phase 1 build: agent capture and AI verification first, then tenant app and live tours |
| C − 6 months | Field tests: 10 properties; collect reference examples; tune AI thresholds |
| C − 5.5 months | **Pilot launch in Kumasi:** 3–5 agents, Ayeduase, Kotei, Bomso |
| C − 5.5 → C − 1 month | Pilot runs; weekly metrics review; approach REAC, Rent Control and 1–2 developers for a pilot letter or MoU |
| C − 2 months | Apply for any AREF pitch or exhibition slot; book booth |
| C − 1 month | Pitch deck with real pilot numbers; booth demo (agent filming a room live, appearing in the app); one-pagers |
| C | AREF 2027 |

If AREF 2027 is less than 9 months away, shorten the build by holding Phase 1 to: guided capture + AI checks, feed, listing detail, live tours, and the review queue. Everything else waits.

---

## 4. Low-tech pilot (start now, before the app)

Purpose: prove that tenants will rent from filmed listings and live video tours, and collect the first numbers, while the app is being built.

1. **Recruit 2–3 agents** in Ayeduase/Kotei. Pay a fixed amount per listing filmed to the standard, plus a bonus per let.
2. **Use the shot list** from the builder spec (Section 7.3) as a printed checklist. Agents film on their phones.
3. **Review every listing** yourself before posting: every shot present, clear, honest about defects.
4. **Publish** on a RentEasy Instagram and TikTok account (one post per listing, room by room) and a WhatsApp channel. Every post says "Free live video tour. No viewing fee."
5. **Live tours** by WhatsApp video call, booked by WhatsApp message.
6. **Collect fees** manually by MoMo to the company account, with written receipts. Use the fees and refund rules in business-model.md.
7. **Track in a spreadsheet:** listings, enquiries, tours, in-person visits, lets, days to let, fees collected, and the survey answers (business-model.md, Section 6).
8. **Run for 6–8 weeks.** Target: 30–50 listings, 10+ lets.

What you learn here sets the real numbers in the business model and goes straight into the AREF pitch.
