# RentEasy — Message Templates (WhatsApp, SMS, Push)

**Version:** 1.0 · 3 December 2026
**Related:** [Builder specification](RentEasy_Builder.md), Sections 5, 8.6, 9 and 13.1

---

## 1. Rules for all messages

- **WhatsApp business-initiated messages must use templates approved by Meta.** Submit every WhatsApp template below in Phase 0; approval can take days and some will be rejected and need rewording.
- Meta categories used: **Authentication** (one-time codes), **Utility** (bookings, reminders, account and listing updates), **Marketing** (new-listing alerts; only to users who opted in).
- Variables are written `{{1}}`, `{{2}}`… as in WhatsApp templates. The `key` column is the template key in the `message_templates` table.
- **SMS fallback:** if a WhatsApp message fails or the user has no WhatsApp, send the SMS version. Keep SMS within 160 characters (1 segment) where possible; avoid characters outside the GSM-7 set (no curly quotes or emoji) so a message is not split into many parts.
- Sender name: `RentEasy` (register the SMS sender ID with the SMS provider).
- Every tenant message about a visit or payment ends with the **safety line**: "Never pay an agent directly. All payments go through RentEasy."
- Language: English at launch. Twi versions are added later with the same keys and `locale = tw`.
- Times are Ghana time (GMT), written like "Thu 4 Dec, 2:00pm".
- Links are short deep links (`https://renteasy.app/l/{id}` style `[DECISION: domain]`) that open the app, or the web page if the app is not installed.

---

## 2. Authentication

| Key | Channel | Category | Text |
|---|---|---|---|
| `otp_login` | SMS | — | `RentEasy code: {{1}}. It expires in 10 minutes. Never share this code with anyone, including RentEasy staff.` |
| `otp_login_wa` | WhatsApp | Authentication | `{{1}} is your RentEasy verification code. For your security, do not share this code.` (Meta's fixed authentication format, with a "Copy code" button) |
| `otp_landlord_mandate` | SMS | — | `RentEasy: {{1}} is your code to sign the agreement for {{2}} with agent {{3}}. Only share it with the agent if you agree to the terms.` |
| `otp_landlord_price_change` | SMS | — | `RentEasy: {{1}} is your code to change the rent for {{2}} to GHS {{3}}/month. Only share it if you agree.` |
| `otp_occupant_consent` | SMS | — | `RentEasy: {{1}} is your code to agree to agent {{2}} filming the room you live in at {{3}} on {{4}}. Only share it if you agree.` |

---

## 3. Tenant messages

| Key | Channel | Category | Text |
|---|---|---|---|
| `tour_booked` | WhatsApp | Utility | `Your live video tour is booked.\n\nRoom: {{1}}\nWhen: {{2}}\nAgent: {{3}}\n\nOpen the RentEasy app 5 minutes before to join. It's free.\n\nNever pay an agent directly. All payments go through RentEasy.` |
| `tour_booked_sms` | SMS | — | `RentEasy: Live tour booked for {{1}}, {{2}} with {{3}}. Join in the app. Free. Never pay an agent directly.` |
| `tour_reminder_24h` | WhatsApp | Utility | `Reminder: your live tour of {{1}} is tomorrow, {{2}}, with {{3}}.\n\nThink about what you want to see: water pressure, ceilings, the bathroom, the street.\n\nCan't make it? Reschedule in the app: {{4}}` |
| `tour_reminder_30m` | Push + SMS | — | `Your live tour of {{1}} starts in 30 minutes. Open RentEasy to join.` |
| `tour_starting` | Push | — | `{{1}} is ready at the property. Tap to join your live tour.` |
| `tour_agent_changed` | WhatsApp | Utility | `Update: your tour of {{1}} on {{2}} is now with agent {{3}}. Nothing else has changed.` |
| `tour_rescheduled_by_agent` | WhatsApp | Utility | `Agent {{1}} has asked to move your tour of {{2}} to {{3}}. Accept or choose another time in the app: {{4}}` |
| `tour_cancelled` | WhatsApp | Utility | `Your tour of {{1}} on {{2}} has been cancelled because {{3}}. We're sorry. See similar rooms: {{4}}` |
| `visit_booked` | WhatsApp | Utility | `Your in-person visit is booked.\n\nRoom: {{1}}\nWhen: {{2}}\nMeet: {{3}}\nAgent: {{4}} (will show a RentEasy ID)\n\nThe visit is free. Never pay anyone at the property. All payments go through RentEasy.` |
| `visit_feedback` | Push | — | `How was your visit to {{1}}? Rate it and tell us what's next.` |
| `saved_price_changed` | WhatsApp | Utility | `A room you saved has a new price: {{1}} is now GHS {{2}}/month (was GHS {{3}}). View: {{4}}` |
| `saved_unavailable` | Push | — | `{{1}} is no longer available. We've found similar rooms for you.` |
| `new_matching_listing` | WhatsApp | Marketing | `New room filmed today in {{1}}: {{2}}, GHS {{3}}/month. Every room filmed and checked. Live tour available. View: {{4}}\n\nReply STOP to stop these alerts.` |
| `report_received` | WhatsApp | Utility | `Thanks for your report about {{1}}. Our team will look into it within 24 hours and update you here. Reference: {{2}}` |
| `report_outcome` | WhatsApp | Utility | `Update on your report {{1}}: {{2}}` |
| `reservation_fee_paid` (Phase 2) | WhatsApp | Utility | `Payment received: GHS {{1}} move-in fee for {{2}}. Receipt: {{3}}\n\nWe're confirming with the landlord. You'll hear from us within 24 hours, or your fee is refunded automatically.` |
| `reservation_confirmed` (Phase 2) | WhatsApp | Utility | `Good news: the landlord has confirmed {{1}} for you.\n\nNext: meet agent {{2}} on {{3}} to sign the tenancy agreement. Pay the advance only as written in the agreement.\n\nNever pay an agent directly.` |
| `reservation_refunded` (Phase 2) | WhatsApp | Utility | `Your GHS {{1}} fee for {{2}} has been refunded to {{3}} because {{4}}. It can take up to 3 working days to arrive.` |
| `move_in_check` (Phase 2) | Push | — | `Moving in today? Film your 5-minute move-in check in the app. It protects you if there's a dispute later.` |

---

## 4. Agent messages

| Key | Channel | Category | Text |
|---|---|---|---|
| `agent_tour_booked` | Push + WhatsApp | Utility | `New live tour: {{1}} on {{2}}. Tenant wants to see: {{3}}.` |
| `agent_tour_reminder` | Push | — | `Live tour of {{1}} in 15 minutes. Be at the property with good signal.` |
| `agent_shot_rejected` | Push | — | `Shot rejected at {{1}}: {{2}}. Reason: {{3}}. Retake before you leave.` |
| `agent_listing_approved` | Push | — | `{{1}} is live. Nice work.` |
| `agent_changes_requested` | Push + WhatsApp | Utility | `Changes needed on {{1}}: {{2}} shot(s) to redo. See the reasons in the app.` |
| `agent_landlord_no_reply` | Push | — | `{{1}} hasn't confirmed {{2}} is still available. Listing paused. Please call them today.` |
| `agent_report` | Push | — | `A tenant reported a problem with {{1}}. Ops will contact you.` |
| `agent_licence_expiry` | WhatsApp | Utility | `Your REAC licence expires on {{1}}. Renew it and send the new certificate to Ops to keep working without a break.` |

---

## 5. Landlord messages

Landlords have no app in Phase 1; all contact is WhatsApp with SMS fallback.

| Key | Channel | Category | Text |
|---|---|---|---|
| `landlord_welcome` | WhatsApp | Utility | `Welcome to RentEasy, {{1}}. Agent {{2}} has signed up {{3}}. Your agreement is attached. We'll film the property, check every shot, and show it only to serious tenants. You pay nothing unless we fill your room.` (with PDF attachment) |
| `landlord_listing_live` | WhatsApp | Utility | `{{1}} is now live on RentEasy at GHS {{2}}/month. We'll send you a quick check every week to confirm it's still available.` |
| `landlord_availability_check` | WhatsApp | Utility | `Hello {{1}}, is {{2}} at {{3}} still available to rent?\n\nReply 1 for YES\nReply 2 for NO, it has been rented\nReply 3 to talk to your agent` (quick-reply buttons: Yes / No, rented / Call me) |
| `landlord_availability_check_sms` | SMS | — | `RentEasy: Is {{1}} at {{2}} still available? Reply 1 YES, 2 NO (rented), 3 CALL ME.` |
| `landlord_availability_thanks_yes` | WhatsApp (session reply) | — | `Thank you. {{1}} stays live on RentEasy.` |
| `landlord_availability_thanks_no` | WhatsApp (session reply) | — | `Thank you. We've taken {{1}} off RentEasy. Was it rented to a tenant who toured it through RentEasy? Reply 1 YES or 2 NO.` |
| `landlord_tour_activity` | WhatsApp | Utility | `This week {{1}} had {{2}} views and {{3}} live tours on RentEasy.` |
| `landlord_tenant_reserved` (Phase 2) | WhatsApp | Utility | `A tenant has reserved {{1}} and paid their RentEasy fee. Agent {{2}} will call you to arrange signing. Please confirm within 24 hours.` |
| `landlord_fee_invoice` | WhatsApp | Utility | `Invoice {{1}}: GHS {{2}} RentEasy success fee for {{3}} (tenant moved in on {{4}}). Pay by MoMo within 7 days: {{5}}` |
| `landlord_fee_receipt` | WhatsApp | Utility | `Payment received: GHS {{1}} for invoice {{2}}. Thank you. Receipt: {{3}}` |

---

## 6. Inbound reply handling

| Inbound text or button | Action |
|---|---|
| `1`, `yes`, `YES`, "Yes" button | Availability confirmed; `last_availability_confirmed_at` updated |
| `2`, `no`, `rented`, "No, rented" button | Listing paused; follow-up question `landlord_availability_thanks_no`; agent task |
| `3`, `call`, "Call me" button | Agent task "Call landlord" |
| `STOP` (any case) | Opt out of marketing messages; confirm "You won't get new-room alerts any more." |
| Anything else | Forward to the agent's task list; auto-reply "Thanks, your agent will get back to you." |

Replies within 24 hours of a business message are in the WhatsApp customer-service window and can be free-form; after that, only approved templates can be sent.
