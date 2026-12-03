# RentEasy — Builder Specification

**Version:** 2.0 (supersedes the AI-chat-centred PRD/SRS v1.0 of 22 Feb 2026)
**Date:** 3 December 2026
**Status:** Ready to build: Phase 0 and Phase 1
**Audience:** Engineers, designers and AI coding agents building the RentEasy apps
**Clickable mockup:** https://claude.ai/artifact/Cmz9b9px5T6x8X5S9bdFXF (private to the owner until shared)

---

## How to use this document

This file is the single source of truth for building RentEasy. It is written so that a developer, or an AI coding agent, can build the product from it without other documents.

- Sections 1–4 explain **what** we are building and **why**. Read them once.
- Sections 5–13 are the **build spec**: screens, the capture system, AI verification, data model, APIs, integrations.
- Sections 14–18 cover **quality, security, compliance and delivery**.
- Anything marked `[DECISION]` is an open choice that the product owner must settle. Do not guess; build behind a config flag or an interface so the choice can be made later.
- Anything marked `[YOUR FEE]` or `[CONFIG]` is a value that must come from configuration, never hard-coded.

Where this file and the older PRD/SRS disagree, **this file wins**. The old AI chat assistant is **out of scope**.

---

## 1. Product summary

RentEasy is a rental platform **built for Ghana and focused only on Ghana**. It launches in Kumasi, then Accra, then other Ghanaian cities (Tema, Takoradi, Cape Coast, Tamale, Ho and others). It lets people find a home **without wasted trips, repeated viewing fees or a heavy agent fee**.

It works because:

1. **RentEasy employs its own licensed agents.** They find properties, agree terms with landlords, and film every property using the RentEasy agent app.
2. **Every listing is filmed in a guided, systematic way.** The agent app tells the agent exactly what to film in each room — the sink with the tap running, the toilet with a flush, the shower and pipes, the ceiling, and so on.
3. **AI checks every shot at the moment of filming.** A listing cannot go live until every required shot has been verified as correct, clear, and filmed at the listing's address on that day.
4. **Tenants browse listings like an Instagram feed**, explore every room in a structured walk-through, and **book a free live video tour** where the agent walks the property and shows whatever the tenant asks to see.
5. **Tenants only travel for the one or two homes they already like.**

### 1.1 One-line pitch

> Every room filmed, every agent licensed, every tenancy on record.

### 1.2 What we are NOT building (now)

- A conversational AI house-hunting assistant (dropped).
- A self-service listing portal where landlords upload their own photos. Only RentEasy agents create listings.
- Escrow that holds tenants' money on RentEasy's own account (regulatory risk; see Section 17).
- True 3D scanning (later phase; see Section 19).

---

## 2. Problems we solve

| Who | Problem today | How RentEasy fixes it |
|---|---|---|
| Tenant | Pays a viewing fee every time an agent shows a room, often for rooms that don't match the description | Free live video tours; full room-by-room media before any trip |
| Tenant | Fake or already-taken listings | Only agent-filmed, AI-verified listings; weekly availability checks |
| Tenant | Agent fee around 10% of a 1–2 year advance | One low, transparent fee `[YOUR FEE]` |
| Tenant | Hidden defects discovered after moving in | Required ceiling, pipe, water-flow and meter shots; defects must be filmed and tagged |
| Landlord | Strangers calling all day; unreliable agents quoting wrong prices | One RentEasy agent manages the listing on agreed written terms |
| Agent | No records; tenants bypass them; commission disputes | Salaried RentEasy agents with performance bonuses; every introduction logged |
| Regulator | Informal, unrecorded tenancies; disputes with no evidence | Licensed agents, written terms, dated and GPS-stamped condition records |

---

## 3. Users and roles

| Role | Description | App |
|---|---|---|
| **Tenant** | Person looking for a room or home | Tenant app (mobile) + web |
| **Agent** | RentEasy-employed, licensed field agent. Signs landlords, films properties, runs live tours | Agent app (mobile) |
| **Reviewer** | RentEasy staff who checks listings before they go live | Admin console (web) |
| **Ops admin** | Manages agents, landlords, disputes, settings | Admin console (web) |
| **Landlord** | Property owner. Does not upload anything. Signs the mandate on the agent's phone and answers availability checks by WhatsApp/SMS | No app in Phase 1. WhatsApp/SMS only |

One mobile codebase serves both the tenant and agent experiences, switched by role after login. Agents can only be created by an Ops admin; tenants self-register.

---

## 4. Principles every feature must follow

1. **No trip without information.** A tenant must be able to answer "is this worth visiting?" from the app alone.
2. **Media is evidence.** Every photo and video is captured in the app, stamped with location and time, and cannot be replaced by gallery uploads.
3. **Honesty beats polish.** Defects are filmed and shown, never hidden. A listing with a visible stain and a note is better than a perfect-looking listing that lies.
4. **Agents are guided, not trusted blindly.** The app tells them what to film and checks that they did.
5. **Works on real Ghanaian networks and phones.** Mid-range Android, patchy 3G/4G, expensive data.
6. **Money never hides.** Every cost is shown in GHS before the tenant commits.

---

## 5. Screens

The screens below match the clickable mockup. Build them in this order.

### 5.1 Tenant: Feed (home)

Purpose: browse listings like Instagram posts.

Layout, top to bottom:
- **Header:** RentEasy wordmark; current area (e.g. "Ayeduase, Kumasi") which opens an area picker; Search and Notifications buttons.
- **Neighbourhood row:** circular chips for nearby areas (Ayeduase, Kotei, Bomso, Ahodwo, Nhyiaeso…). Tapping one filters the feed. A ring marks areas with listings filmed in the last 7 days.
- **Filter chips:** All, Chamber & hall, Single room, Self-contain, 2-bedroom, Apartment, "Live tour today", price bands.
- **Posts** (infinite scroll), each with:
  - Agent header: avatar, name, verified badge, "Filmed N days ago · GPS verified on site".
  - Media carousel (square, 1:1). Each slide shows a pill with room name, shot name and type ("Bathroom · Shower, pipes and water flow · Video 0:08"). Tap or swipe to advance. Counter "3 / 18". Badge "Live tour available" when the agent has open slots in the next 72 hours.
  - Carousel dots.
  - Action row: Save, Share (opens WhatsApp share with deep link), primary button **Request live tour**.
  - Caption: price per month, room type, short description, chips ("No viewing fee", "38 shots · 6 rooms", "Available 1 Jan").
  - Link: "View every room and details".
- **Bottom navigation:** Home, Map, Tours, Saved, Profile.

Rules:
- The carousel shows a curated order: cover shot, then one key shot per room, then the compound walk-in. Max 12 slides in the feed; the full set is on the listing screen.
- Videos in the feed autoplay muted only on Wi-Fi or when the user has enabled "Autoplay on mobile data" (default off).
- Listings older than the availability check window (Section 8.6) without confirmation are hidden.

### 5.2 Tenant: Listing detail (room by room)

- **Hero media** (top 280 px) showing the selected shot, with "Filmed in app · {date}" badge and back button.
- **Price block:** monthly rent, title (room type + area), distance to a key landmark (e.g. "8 min walk to KNUST main gate"), available-from date.
- **Room tabs:** one tab per room in the property (Living, Bedroom 1, Bathroom 1, Kitchen, Compound, Utilities…) with a count of shots.
- **Shot grid:** 3 columns of thumbnails for the selected room, each labelled with the shot name; video thumbnails show a play icon and duration. Tapping a thumbnail shows it in the hero; long-press opens full-screen viewer with swipe between shots in that room.
- **What you pay:** rent advance (months × rent), viewing fee (always "Free"), RentEasy fee `[YOUR FEE]`, total.
- **The basics:** water source, power (prepaid/postpaid), bathroom (private/shared), max occupants, furnishing, parking, security.
- **Agent notes / defects:** every defect the agent tagged, each linking to the shot that shows it.
- **Map:** approximate location (exact pin shown only after a live tour is booked) `[DECISION: exact vs approximate before booking]`.
- **Sticky footer:** "Ask a question" (in-app message to the agent) and **Request live tour**.

### 5.3 Tenant: Book a live tour

- Property summary card (thumbnail, title, price, agent).
- Explanation: "The agent walks the property on a video call. Ask to see anything. Travel only if you like it."
- **Day picker** (next 7 days that have slots) and **time slots** (15-minute tours by default `[CONFIG]`), generated from the agent's availability (Section 9.2).
- **"Ask the agent to focus on"** multi-select chips: Water pressure, Bathroom, Ceilings, Street & access, Phone signal, Noise level, plus free text.
- Cost block: Live tour — Free; In-person viewing later — Free.
- **Confirm** button. On confirm: booking created, tenant and agent notified, reminders scheduled (24 h and 30 min before).

### 5.4 Tenant: Live virtual tour (in call)

- Full-screen agent camera.
- Top bar: LIVE badge, elapsed time, agent name, property title.
- **Room progress strip:** rooms the agent has shown (ticked), the current room, rooms still to show. The agent sets the current room from their side; the tenant can tap a room to ask the agent to go there.
- Tenant self-view (small, top right; can be hidden; tenant camera off by default).
- **Quick requests:** one-tap chips — Open the tap, Flush the toilet, Show the ceiling, Turn on the shower, Show the meter, Go outside — that send a request to the agent's screen. A confirmation toast shows "Sent to {agent}: {request}".
- Controls: mute, snapshot (saves a still to the tenant's saved items for this listing), end call, **Reserve this room**.
- On end: rating prompt (1–5 + optional comment) and next-step options: Reserve, Book in-person visit, Not for me (reason).

### 5.5 Tenant: other screens

- **Map:** listing pins with price labels; clustering; filter chips shared with the feed.
- **Saved:** saved listings and snapshots from live tours; removed listings shown greyed with "No longer available".
- **Tours:** upcoming and past live tours and in-person visits.
- **Reserve flow** (Phase 2, Section 12): summary of terms → pay `[YOUR FEE]` reservation via MoMo → landlord confirmation → move-in checklist.
- **Profile:** name, phone, ID verification status, notification settings, data-saving settings, help, delete account.
- **Onboarding:** phone number → OTP → name → optional preferences (areas, budget, room type) used only to sort the feed.

### 5.6 Agent: guided capture

The most important screen in the product. Full spec in Section 7 and Section 8.

- Header: "Agent app · New listing", property title, overall progress "N of M shots" with progress bar.
- **Room stepper:** chips for every room in the property: done (ticked), current (with "3/6"), to do (dashed).
- **Camera view** with:
  - GPS status: "GPS locked · matches listing address" (or a blocking warning).
  - Date and time stamp.
  - Framing guide for the current shot.
  - **AI detection overlay:** a box around the detected object with label and confidence ("AI: Toilet · 97%").
  - **Live checklist** for the current shot ("Toilet in frame ✓ · Lid open ✓ · Flush detected — waiting").
  - "Example" thumbnail showing what a good shot looks like.
- **Current shot card:** "Shot 3 of 6 · Video 5s", shot name, instruction text.
- **Shot list** for the room: done items show "AI verified".
- Controls: Retake, record/shutter (enabled only when pre-checks pass), Note defect.
- **Rejection state:** a card explaining why the shot failed and how to fix it ("Shot rejected by AI: too dark. Switch on the bathroom light and retake.").

### 5.7 Agent: other screens

- **Today:** upcoming live tours, listings with pending availability checks, rejected shots to redo, new landlord leads.
- **New property:** landlord details → property details → room plan (Section 7.2) → mandate signature → guided capture → submit for review.
- **My listings:** status (Draft, Capturing, In review, Changes requested, Live, Paused, Let), quick actions.
- **Live tour console:** agent side of the call. Shows the tenant's focus list, incoming quick requests (each can be ticked "Shown"), a room selector to update the tenant's progress strip, and a notes field.
- **Availability:** the agent sets weekly slots for live tours and in-person visits, and blocks time off.
- **Performance:** listings captured, first-time AI pass rate, tours run, lets closed, tenant rating.

### 5.8 Admin console (web)

- **Review queue:** listings submitted for review, oldest first. For each: every shot with its AI result, GPS map of capture points, defect list, mandate PDF. Actions: Approve (goes live), Request changes (per shot, with reason), Reject.
- **Listings:** search, filter by status/area/agent; pause or unpublish.
- **Agents:** create, suspend, licence details and expiry, performance.
- **Landlords:** contact, properties, mandates, availability response history.
- **Tours and bookings:** all scheduled and past tours; no-shows; ratings.
- **Disputes:** case view with the dated listing media as evidence.
- **Settings:** fees, slot length, availability-check interval, shot templates, AI thresholds.
- **Analytics:** the pilot metrics in Section 16.

---

## 6. Design system

Matches the mockup.

| Token | Value | Use |
|---|---|---|
| `color.ink` | `#121417` | Primary text, dark buttons |
| `color.inkMuted` | `#555B61` | Secondary text (passes 4.5:1 on white) |
| `color.surface` | `#FFFFFF` | Background |
| `color.surfaceAlt` | `#F4F5F6` | Info blocks |
| `color.line` | `#ECEEF0` | Dividers |
| `color.border` | `#D5D9DD` | Outline buttons and chips |
| `color.brand` | `#0E7C5A` | Primary actions, verified states |
| `color.brandDark` | `#0A5E44` | Brand text on light tints |
| `color.brandTint` | `#E8F3EE` | Success and "Free" chips |
| `color.live` | `#F5B83D` | LIVE badges only |
| `color.warnTint` | `#FFF4DC` / text `#5C3D00` | Defects, current shot card |
| `color.danger` | `#C4320A` | End call, record, rejection |
| `color.cameraBg` | `#24313A` | Camera and call backgrounds |
| `font.display` | Space Grotesk 600–700 | Prices, titles, wordmark |
| `font.body` | Inter 400–700 | Everything else |
| `radius.chip` | full (pill) | Chips, buttons |
| `radius.card` | 10–14 px | Cards, thumbnails |
| `touch.min` | 44 × 44 px | Every interactive element |

Rules: no emoji in UI; icons are 1.8 px stroke line icons; the amber `live` colour is reserved for live states; text contrast at least 4.5:1; all controls have accessible labels.

---

## 7. Property structure and shot templates

### 7.1 Concepts

- **Property:** a building or compound at one address (GPS point + written address + Ghana Post GPS digital address).
- **Unit:** the rentable thing (a room, a chamber & hall, an apartment). A property can have many units. **A listing is one unit.**
- **Room:** a space within the unit (or shared space in the property) — Living, Bedroom, Bathroom, Kitchen, Compound, Utilities.
- **Shot:** one required photo or video of a room, defined by a **shot template**.

### 7.2 Room plan

Before filming, the agent builds the unit's room plan: how many bedrooms, bathrooms (private or shared), kitchen (private, shared, none), whether there is a living room, and which shared spaces apply (compound, parking, laundry area). The app generates the shot list from the room plan and the templates below. The agent cannot remove a required shot; they can mark one "Not applicable" with a reason, which the reviewer must approve.

### 7.3 Shot templates (v1)

Type: **P** = photo, **V(n)** = video of at least n seconds. "AI checks" are what the verification pipeline confirms (Section 8). Every template is stored as data (Section 10) so Ops can change it without an app release.

**Living area**
| # | Shot | Type | Instruction | AI checks |
|---|---|---|---|---|
| L1 | Wide from entrance | P | Stand in the doorway, phone level, whole room in frame | Indoor room, wide view, light OK, level |
| L2 | Opposite corner | P | Walk to the far corner and shoot back toward the door | Indoor room, different angle from L1 |
| L3 | Windows | P | Show windows, burglar-proofing and curtains if any | Window in frame |
| L4 | Sockets & switches | P | Close shot of sockets and switches | Socket or switch visible |
| L5 | Ceiling fan / AC running | V5 | Switch it on and film it running (skip if none, with reason) | Fan or AC visible; motion detected |
| L6 | Ceiling | P | Point straight up; include any stains | Ceiling in frame; defect scan |

**Bedroom** (repeat per bedroom)
| # | Shot | Type | Instruction | AI checks |
|---|---|---|---|---|
| B1 | Wide from doorway | P | Whole room in frame | Indoor room, wide view, light OK |
| B2 | Opposite corner | P | Shoot back toward the door | Different angle from B1 |
| B3 | Windows & burglar-proof | P | Show windows and their security | Window in frame |
| B4 | Wardrobe / storage | P | Open wardrobe doors if fitted | Wardrobe or "none" confirmed |
| B5 | Sockets & switches | P | Close shot | Socket or switch visible |
| B6 | Ceiling | P | Point straight up | Ceiling in frame; defect scan |

**Bathroom** (repeat per bathroom; mark private or shared)
| # | Shot | Type | Instruction | AI checks |
|---|---|---|---|---|
| W1 | Wide from doorway | P | Whole bathroom in frame, light on | Bathroom scene, light OK |
| W2 | Sink with tap running | V5 | Open the tap fully and hold steady | Sink in frame; tap open; water flowing |
| W3 | Toilet seat + flush | V5 | Lift the lid, then flush; keep bowl and cistern in frame | Toilet in frame; lid open; flush detected |
| W4 | Shower, pipes + water flow | V8 | Turn the shower on; pan from the head down the pipes to the drain | Shower head; water flowing; pipes and drain visible |
| W5 | Bath area / floor | P | Show floor, tiles and drain | Floor and drain visible; light OK |
| W6 | Ceiling | P | Point straight up; include stains and leaks | Ceiling in frame; defect scan |

**Kitchen** (if any)
| # | Shot | Type | Instruction | AI checks |
|---|---|---|---|---|
| K1 | Wide from doorway | P | Whole kitchen in frame | Kitchen scene |
| K2 | Sink with tap running | V5 | Open the tap fully | Sink; water flowing |
| K3 | Counter & storage | P | Show worktop and cupboards | Counter or cabinets visible |
| K4 | Ventilation | P | Window, extractor or vent | Window or vent visible |
| K5 | Ceiling | P | Point straight up | Ceiling in frame; defect scan |

**Compound / exterior**
| # | Shot | Type | Instruction | AI checks |
|---|---|---|---|---|
| C1 | Walk in from the main road | V30 | Start at the nearest main road and walk to the gate without cutting | Outdoor; continuous walk; GPS path starts ≥ 50 m away `[CONFIG]` |
| C2 | Gate & entrance | P | Show the gate and how it locks | Gate or door visible |
| C3 | Compound wide | P | Whole compound | Outdoor yard |
| C4 | Parking | P | Where a car would park (or "none") | Parking area or "none" confirmed |
| C5 | Street view | P | Turn around at the gate and film the street | Street visible |

**Utilities**
| # | Shot | Type | Instruction | AI checks |
|---|---|---|---|---|
| U1 | Water source | P | Poly tank, borehole or Ghana Water connection | Tank or pipe connection visible |
| U2 | Water pressure | V6 | Open the nearest tap fully | Water flowing |
| U3 | Electricity meter | P | Show the meter; prepaid or postpaid must be readable | Meter visible; type readable |
| U4 | Fuse box / distribution board | P | Close shot | Electrical panel visible |

**Defect shots** (unlimited, any room): "Note defect" opens the camera for an extra photo or video, then asks for a category (Water stain, Leak, Crack, Mould, Broken fitting, Pest sign, Other) and a short note. Defects appear on the listing.

---

## 8. AI shot verification

### 8.1 Goal

No listing goes live unless every required shot has been confirmed as:
1. **The right subject** (e.g. a toilet for W3),
2. **The right action** (e.g. the flush happened, the water is flowing),
3. **Good enough quality** (sharp, lit, steady, long enough),
4. **Authentic** (filmed live, in the app, at the listing address, on the capture date, not reused).

Feedback must reach the agent **while they are still at the property**.

### 8.2 Three layers

| Layer | Runs | Purpose | Latency target |
|---|---|---|---|
| **L1: Device pre-checks** | On the phone, before and during recording | Quality, GPS, basic object presence. Blocks obviously bad shots instantly. Works offline | < 100 ms per frame |
| **L2: Server verification** | Backend, after upload | Confirms subject + action against the shot template using a vision AI model; defect scan; duplicate and recapture checks | < 60 s per shot after upload completes |
| **L3: Human review** | Admin console | Final approval of the listing. 100% of listings in the pilot; sampling later | < 24 h per listing |

### 8.3 L1: on-device checks

Implement as camera frame processors (Section 13.2). All thresholds live in config and are tuned during the pilot.

| Check | Method | Default threshold `[CONFIG]` | Agent message on fail |
|---|---|---|---|
| Sharpness | Variance of Laplacian on a downscaled grey frame | ≥ 100 | "Too blurry. Hold the phone still." |
| Brightness | Mean luminance; % of clipped pixels | mean 60–200; < 20% clipped | "Too dark. Switch on the light." / "Too bright. Avoid pointing at the window." |
| Steadiness | Gyroscope angular velocity during video | < 1.5 rad/s average | "Too shaky. Move more slowly." |
| Level | Accelerometer roll | within ±10° for wide shots | "Hold the phone level." |
| Orientation | Device orientation | Portrait for all shots `[DECISION: portrait vs landscape]` | "Turn the phone upright." |
| Duration | Recording length | ≥ template minimum | Record button stays active until minimum reached |
| Ceiling | Device pitch | ≥ 60° upward for ceiling shots | "Point the camera straight up." |
| GPS lock | Location accuracy | ≤ 25 m | "Waiting for GPS…" (blocks recording) |
| Geofence | Distance from property pin | ≤ 75 m (except C1 start) | "You are not at this property." (blocks) |
| Mock location | OS mock-location flag (Android), jailbreak/root signals | Not allowed | "Location spoofing detected." (blocks, alerts Ops) |
| Object presence | Lightweight on-device object detector (COCO classes: toilet, sink, bed, couch, refrigerator, oven, microwave, tv, chair, dining table) | ≥ 0.6 confidence for the template's expected class, where one exists | Live checklist item stays unticked |

Rules:
- The shutter or record button is disabled until GPS lock, geofence, brightness and sharpness pass. Object presence is advisory on device (shown in the checklist) and enforced on the server.
- The live checklist (Section 5.6) shows each template check: ticked when L1 can confirm it, "waiting" when only L2 can confirm it (e.g. "Flush detected — waiting").
- Gallery and file uploads are not possible anywhere in the agent app.

### 8.4 L2: server verification

Triggered when a shot finishes uploading.

**Pipeline per shot:**
1. **Integrity:** verify the capture signature (Section 8.5). Fail → reject as "Not captured in app".
2. **Metadata:** GPS within geofence, capture time within the capture session, device ID matches the agent's registered device.
3. **Frame sampling:** photos as-is; videos sampled at 1 frame per second plus first and last frame (max 12 frames). Downscale to 768 px on the long edge.
4. **Duplicate check:** perceptual hash (pHash) of each frame compared with every frame in the media store. Hamming distance ≤ 6 against a **different property** → flag "Possible reused media" for human review. Against the same property's earlier listing → allowed (re-listing).
5. **Recapture check:** the vision model is asked whether the image appears to be a photo of a screen or a printed photo (moiré, bezels, glare). Positive → reject.
6. **Template verification:** send the sampled frames and the shot template to the vision AI model with the prompt in Section 8.4.1. Parse the JSON result.
7. **Defect scan** (ceiling, bathroom and kitchen shots): ask the model to list visible defects with frame index and short description. Each detected defect is shown to the agent as "Possible stain found — confirm and tag?". The agent must either tag it as a defect or mark it "Not a defect" (the reviewer sees both).
8. **Decision:**
   - All required checks `pass` with confidence ≥ 0.8 `[CONFIG]` → shot status `verified`.
   - Any required check `fail` → `rejected` with the model's reason mapped to an agent-friendly message.
   - Otherwise → `needs_review` (human reviewer decides; the agent may continue).
9. **Push the result** to the agent app in real time (WebSocket or push notification).

#### 8.4.1 Verification prompt (template)

The model interface must be provider-agnostic (`VisionVerifier` interface, Section 13.4). The prompt:

```
You are checking a photo or video taken by a property agent for a rental listing.

Shot required: {template.name}
Room: {room.type}
Instruction given to the agent: {template.instruction}
Checks to confirm:
{for each check: "- id: {check.id} | {check.description}"}

You are given {n} frames in time order (frame 0 first).

For each check, decide pass, fail or unsure, using only what is visible.
Also report image problems (too dark, blurry, obstructed, wrong room, photo of a screen).
Do not guess. If you cannot see it clearly, answer unsure.

Reply with JSON only:
{
  "checks": [{"id": "...", "result": "pass|fail|unsure", "confidence": 0.0-1.0, "evidence_frame": int|null, "reason": "short"}],
  "problems": [{"type": "dark|blurry|obstructed|wrong_subject|screen_recapture|other", "detail": "short"}],
  "defects": [{"category": "water_stain|leak|crack|mould|broken_fitting|pest_sign|other", "frame": int, "detail": "short"}]
}
```

Validate the JSON against a schema; on invalid output retry once, then mark `needs_review`.

#### 8.4.2 Checks that need action detection

| Check | How to confirm |
|---|---|
| Water flowing | Model confirms visible stream in ≥ 2 sampled frames; optionally audio energy in the 1–4 kHz band during the clip (water noise) as a supporting signal |
| Toilet flush | Model compares early and late frames (lid up, water movement or cistern lever pressed); audio spike supporting signal |
| Fan/AC running | Model confirms blade blur or visible motion between frames |
| Continuous walk (C1) | GPS track from the capture session shows continuous movement from ≥ 50 m away to the gate, no gaps > 10 s |

### 8.5 Capture integrity

Every capture is signed on the device so the server can prove it came from the agent app at that time and place.

1. At the start of a capture session the app requests a **session nonce** from the server (requires connectivity once per property; if offline, the app uses a device-generated nonce and the session is marked `offline_start`, which forces human review of timestamps).
2. For each shot the app builds a manifest: `{session_id, nonce, shot_template_id, sha256(file), captured_at (device + monotonic clock), gps {lat, lng, accuracy}, device_id, app_version}`.
3. The manifest is signed with a per-device private key held in the OS keystore (Android Keystore / iOS Secure Enclave), registered when the agent's device is enrolled.
4. Server verifies the signature and that `sha256(file)` matches the uploaded bytes.
5. Use platform attestation (Play Integrity API on Android, App Attest on iOS) at device enrolment and at session start.

### 8.6 Listing publish gates

A listing moves from `in_review` to `live` only when **all** are true:
- Every required shot is `verified` or approved by a reviewer.
- Every AI-suggested defect has been tagged or dismissed by the agent.
- A signed landlord mandate is attached (Section 9.1).
- Rent, advance, fees and availability date are filled in.
- A reviewer has approved the listing.

A live listing is **re-confirmed** every 7 days `[CONFIG]` by an automatic WhatsApp/SMS to the landlord ("Is Room 3 at {address} still available? Reply 1 for Yes, 2 for No"). No answer within 48 h → listing paused and the agent is tasked to call. Media older than 90 days `[CONFIG]` → the agent is tasked to re-film changed rooms.

### 8.7 Training data for our own model (Phase 3)

Every verified shot is a labelled example: we know the room, the shot and the checks that passed. Store all frames, model outputs and reviewer decisions (Section 10, `shot_verifications`) so that a custom on-device model can be trained later. Agents and landlords consent to this use in their agreements.

---

## 9. Agent and landlord operations

### 9.1 Landlord mandate

Before filming, the agent and landlord agree terms on the agent's phone:
- Landlord name, phone, ID type and number (Ghana Card preferred).
- Property address and Ghana Post GPS address.
- Unit(s), monthly rent, advance required (months), deposit if any, utilities arrangement, occupancy limit, available date.
- RentEasy's fee to the landlord, if any `[YOUR FEE]`, and when it is payable.
- Exclusivity period `[DECISION: exclusive mandate yes/no; default 60 days]`.
- Consent to filming and publishing media, and to weekly availability messages.
- Signature: drawn on the screen + OTP sent to the landlord's phone. The app generates a PDF stored with the listing.

The advance field shows a notice when more than 6 months is entered (Rent Act, 1963 (Act 220)) `[DECISION: block, warn, or allow]`; see Section 17.

### 9.2 Agent availability and tours

- Agents set weekly availability blocks per area.
- Tour slots are generated from availability minus existing bookings, with 10 minutes `[CONFIG]` of travel buffer between properties in different areas.
- A tour can only be booked for a listing the agent manages (or a covering agent assigned by Ops).
- No-shows: tenant no-show twice → tenant must confirm by OTP to book again. Agent no-show → automatic apology to the tenant, Ops alerted, counted in performance.

### 9.3 Agent integrity rules (enforced in product)

- Tenants are told on every listing and in every booking confirmation: **"Never pay an agent directly. All payments go through RentEasy."**
- In-app messages between tenant and agent are stored and reportable.
- Tenants rate every tour and every let. Ratings below 3 trigger Ops follow-up.
- Ops can run mystery-shopper tours flagged in the admin console.

---

## 10. Data model

PostgreSQL with PostGIS. All tables have `id uuid pk`, `created_at`, `updated_at`. Money is stored as integer **pesewas** with a `currency` column (default `GHS`).

```
users
  id, role (tenant|agent|reviewer|ops_admin), phone (unique, E.164), name,
  email (nullable), photo_url, status (active|suspended|deleted),
  id_type, id_number_encrypted, id_verified_at, locale, data_saver (bool)

agents
  user_id (fk users), employee_code, reac_licence_no, licence_expires_on,
  base_area_id, active (bool), device_id (fk devices)

devices
  id, user_id, platform (android|ios), public_key, attestation_status,
  enrolled_at, revoked_at

areas
  id, city, name, slug, boundary (geography polygon), centroid (geography point)

landlords
  id, name, phone, id_type, id_number_encrypted, preferred_channel (whatsapp|sms|call),
  notes

properties
  id, landlord_id, area_id, address_text, ghana_post_gps, location (geography point),
  geofence_radius_m (default 75), created_by_agent_id

mandates
  id, property_id, landlord_id, agent_id, terms (jsonb), exclusive_until (date),
  signed_at, landlord_otp_verified_at, pdf_url, status (active|expired|cancelled)

units
  id, property_id, unit_type (single_room|chamber_and_hall|self_contain|one_bed|two_bed|three_bed|apartment|shared_house),
  label, max_occupants, furnished (none|partly|fully), bathroom (private|shared),
  kitchen (private|shared|none), water_source (jsonb), power (prepaid|postpaid|shared),
  parking (bool), security (jsonb)

listings
  id, unit_id, agent_id, mandate_id, status (draft|capturing|in_review|changes_requested|live|paused|let|archived),
  rent_monthly_pesewas, advance_months, deposit_pesewas, renteasy_fee_pesewas,
  available_from (date), description, cover_shot_id, published_at,
  last_availability_confirmed_at, let_at

rooms
  id, listing_id, room_type (living|bedroom|bathroom|kitchen|compound|utilities),
  label ("Bedroom 1"), order_index, shared (bool)

shot_templates
  id, room_type, code ("W3"), name, media_type (photo|video), min_duration_s,
  instruction, example_media_url, checks (jsonb: [{id, description, l1_method, l2_required}]),
  required (bool), version, active (bool)

capture_sessions
  id, listing_id, agent_id, device_id, nonce, offline_start (bool),
  started_at, ended_at, gps_track (geography linestring)

shots
  id, room_id, template_id (nullable for defect shots), session_id, kind (required|defect),
  media_type, storage_key, playback_url, thumbnail_url, duration_s, width, height,
  sha256, manifest (jsonb), signature, captured_at, location (geography point),
  gps_accuracy_m, status (uploading|uploaded|verified|rejected|needs_review|not_applicable),
  na_reason, order_index

shot_verifications
  id, shot_id, layer (device|server|human), model_name, model_version,
  input_frames (jsonb: storage keys), output (jsonb), decision (pass|fail|review),
  reason_code, reason_text, reviewer_id (nullable), created_at

defects
  id, listing_id, room_id, shot_id, category, note, source (agent|ai_confirmed),
  status (open|dismissed|fixed)

media_hashes
  id, shot_id, frame_index, phash (bit(64)), property_id
  -- index for Hamming-distance search (e.g. BK-tree service or pg extension)

saves
  id, user_id, listing_id, created_at

snapshots
  id, user_id, listing_id, tour_id, storage_key, created_at

availability_blocks
  id, agent_id, weekday, start_time, end_time, area_id, valid_from, valid_to

tours
  id, listing_id, tenant_id, agent_id, kind (live|in_person),
  starts_at, ends_at, status (booked|in_progress|completed|cancelled|no_show_tenant|no_show_agent),
  focus (jsonb), video_room_id, rating, rating_comment, outcome (reserve|visit|not_for_me), not_for_me_reason

tour_requests
  id, tour_id, kind (open_tap|flush|ceiling|shower|meter|outside|go_to_room|custom),
  payload (jsonb), sent_at, acknowledged_at

messages
  id, listing_id, tenant_id, agent_id, sender_id, body, created_at, reported (bool)

availability_checks
  id, listing_id, landlord_id, channel, sent_at, response (yes|no|none), responded_at

reservations   (Phase 2)
  id, listing_id, tenant_id, status (pending_payment|paid|landlord_confirmed|moved_in|cancelled|refunded),
  fee_pesewas, payment_id, terms_snapshot (jsonb), moved_in_at

payments       (Phase 2)
  id, user_id, provider (paystack), provider_ref, purpose (reservation_fee|landlord_fee),
  amount_pesewas, status, raw (jsonb)

disputes
  id, listing_id, reservation_id, opened_by, category, description, status, resolution

audit_log
  id, actor_id, action, entity, entity_id, before (jsonb), after (jsonb), created_at

events
  id, user_id, name, props (jsonb), created_at   -- analytics, see Section 16
```

---

## 11. API

REST over HTTPS, JSON, versioned under `/v1`. Auth: short-lived JWT access token (15 min) + rotating refresh token (30 days), issued after phone OTP. Role checks on every endpoint. Pagination by cursor. Errors: `{error: {code, message, details}}`.

### 11.1 Auth
| Method | Path | Notes |
|---|---|---|
| POST | `/v1/auth/otp/request` | `{phone}`; rate limit 3 per 10 min per phone and per IP |
| POST | `/v1/auth/otp/verify` | `{phone, code}` → tokens; creates tenant on first login |
| POST | `/v1/auth/refresh` | rotate refresh token |
| POST | `/v1/devices/enrol` | agents only: `{public_key, attestation}` |

### 11.2 Tenant
| Method | Path | Notes |
|---|---|---|
| GET | `/v1/feed` | `?area_id&unit_type&min_rent&max_rent&live_today&cursor` → posts with curated slides |
| GET | `/v1/listings/{id}` | full listing: rooms, shots (signed playback URLs), defects, costs |
| GET | `/v1/listings/map` | `?bbox&filters` → pins |
| POST/DELETE | `/v1/listings/{id}/save` | save or unsave |
| GET | `/v1/me/saves` | |
| GET | `/v1/listings/{id}/tour-slots` | `?from&to&kind=live` |
| POST | `/v1/tours` | `{listing_id, kind, starts_at, focus[]}` |
| GET | `/v1/me/tours` | |
| POST | `/v1/tours/{id}/join` | returns video room token (Section 13.5) |
| POST | `/v1/tours/{id}/requests` | quick request during call |
| POST | `/v1/tours/{id}/snapshot` | upload still |
| POST | `/v1/tours/{id}/feedback` | rating, outcome |
| POST | `/v1/listings/{id}/messages` | ask the agent a question |

### 11.3 Agent
| Method | Path | Notes |
|---|---|---|
| POST | `/v1/agent/landlords` | create landlord |
| POST | `/v1/agent/properties` | create property with location |
| POST | `/v1/agent/mandates` | terms; triggers landlord OTP |
| POST | `/v1/agent/mandates/{id}/sign` | `{signature_image, landlord_otp}` |
| POST | `/v1/agent/listings` | create listing + room plan → returns generated shot list |
| PATCH | `/v1/agent/listings/{id}` | prices, dates, description |
| POST | `/v1/agent/capture-sessions` | `{listing_id}` → `{session_id, nonce, geofence}` |
| POST | `/v1/agent/shots/upload-url` | `{room_id, template_id, media_type, size}` → resumable upload URL (tus) |
| POST | `/v1/agent/shots/{id}/complete` | manifest + signature; triggers L2 |
| POST | `/v1/agent/shots/{id}/not-applicable` | `{reason}` |
| POST | `/v1/agent/defects` | tag a defect |
| POST | `/v1/agent/listings/{id}/submit` | to review; validates publish gates except reviewer approval |
| GET/PUT | `/v1/agent/availability` | weekly blocks |
| GET | `/v1/agent/today` | dashboard |
| POST | `/v1/agent/tours/{id}/room` | set current room during a call |
| POST | `/v1/agent/tours/{id}/requests/{rid}/ack` | mark a request shown |

### 11.4 Admin
| Method | Path |
|---|---|
| GET | `/v1/admin/review-queue` |
| POST | `/v1/admin/listings/{id}/approve` |
| POST | `/v1/admin/listings/{id}/request-changes` (`{shots: [{id, reason}]}`) |
| POST | `/v1/admin/shots/{id}/decision` |
| CRUD | `/v1/admin/agents`, `/v1/admin/shot-templates`, `/v1/admin/settings` |
| GET | `/v1/admin/metrics` |

### 11.5 Real-time
WebSocket `/v1/ws` (authenticated). Channels:
- `shot.{id}` → verification results to the agent.
- `tour.{id}` → quick requests, current room, call state.
- `user.{id}` → notifications.

### 11.6 Webhooks (inbound)
- `/v1/hooks/whatsapp` — landlord availability replies.
- `/v1/hooks/sms` — same, SMS fallback.
- `/v1/hooks/paystack` — payment events (Phase 2). Verify signatures.
- `/v1/hooks/video` — call started/ended events from the video provider.

---

## 12. Payments (Phase 2)

Phase 1 (pilot) takes **no money in the app**. Fees are collected manually and recorded by Ops, so that the pilot can test demand before payment integration.

Phase 2:
- Provider: **Paystack** (MTN MoMo, Telecel Cash, AirtelTigo Money, cards).
- Tenant pays the **reservation fee** `[YOUR FEE]` in the app. The landlord's rent advance is paid **directly to the landlord** (or via Paystack split payments to the landlord's subaccount), never held on RentEasy's own account. See Section 17.
- Landlord fee `[YOUR FEE]` (if any) is invoiced by RentEasy and paid by MoMo link.
- Refund rules `[DECISION]`: proposed — full reservation-fee refund if the landlord withdraws or the unit does not match the listing; no refund if the tenant withdraws after landlord confirmation.
- Receipts: PDF and WhatsApp message for every payment.
- Mobile Money wallet limits can block large payments; the reservation fee is designed to stay well under typical limits.

---

## 13. Technical architecture

### 13.1 Stack

| Layer | Choice | Notes |
|---|---|---|
| Mobile (tenant + agent) | React Native with Expo (dev client / prebuild), TypeScript | One app, role-based navigation |
| Camera | `react-native-vision-camera` with frame processors | L1 checks at frame rate |
| On-device ML | `react-native-fast-tflite` running a TensorFlow Lite object detector | Use a permissively licensed model (e.g. EfficientDet-Lite0 or SSD MobileNet, Apache-2.0). Avoid AGPL-licensed detectors unless the licence is cleared |
| Web (tenant web + admin) | Next.js, TypeScript | Admin behind SSO + 2FA |
| Backend API | Node.js, TypeScript, NestJS (or Fastify) | Modular: auth, listings, capture, verification, tours, notifications, admin |
| Jobs | BullMQ on Redis | Verification, transcoding hooks, availability checks, reminders |
| Database | PostgreSQL 16 + PostGIS | |
| Cache / realtime | Redis; WebSocket gateway | |
| Object storage | S3-compatible (AWS S3 or Cloudflare R2) | Private buckets; signed URLs |
| Video processing | Managed video service (Mux or Cloudflare Stream) or ffmpeg workers | HLS output at 360p/540p/720p; thumbnails |
| Uploads | tus resumable uploads | Survives network drops |
| Live video | LiveKit (cloud or self-hosted) or Agora `[DECISION]` | WebRTC, data channel for quick requests |
| Vision AI | Vision-capable multimodal model via API behind `VisionVerifier` interface `[DECISION: provider]` | Swappable; log model name/version per call |
| Maps | Google Maps Platform or Mapbox `[DECISION]` | Geocoding, map tiles, distance |
| Push | Firebase Cloud Messaging (Android + iOS) | |
| WhatsApp | WhatsApp Business Platform via a BSP (e.g. 360dialog or Twilio) | Template messages for availability checks and booking reminders. Apply early: approval takes weeks |
| SMS / OTP | Hubtel or another Ghana SMS provider | Fallback for WhatsApp |
| Payments | Paystack (Phase 2) | |
| Hosting | AWS `af-south-1` (Cape Town) or GCP `africa-south1` (Johannesburg) `[DECISION]` | No major cloud has a Ghana region; these are the closest. Use a CDN with Accra edge locations for media. Confirm with the Data Protection Commission whether any data must be stored in Ghana; if so, use a Ghana-based data centre for that data |
| Observability | Sentry (errors), OpenTelemetry + Grafana or Datadog (metrics/traces), PostHog (product analytics) | |
| CI/CD | GitHub Actions; EAS Build for mobile | |

### 13.2 Mobile app structure

```
apps/mobile
  src/
    app/                 # navigation (expo-router)
      (tenant)/feed, listing/[id], tour/book, tour/call, map, saved, tours, profile
      (agent)/today, property/new, listing/[id]/plan, capture/[sessionId], listings, availability, tour/console
      auth/
    features/
      feed/ listing/ tours/ capture/ verification/ messaging/ notifications/
    capture/
      frameProcessors/   # sharpness, brightness, detector
      sensors/           # gyro, accelerometer, pitch
      integrity/         # keystore signing, manifest
      uploadQueue/       # tus queue, retry, offline persistence
    ui/                  # design tokens (Section 6), components
    api/                 # typed client generated from OpenAPI
```

Offline behaviour:
- Agent capture works fully offline after the session starts. Files and manifests are queued on the device (encrypted at rest) and uploaded when connected, Wi-Fi preferred `[CONFIG]`.
- The agent cannot leave the capture flow for a room until L1 checks pass for every shot; L2 results arrive when uploads complete. The "Today" screen lists shots still awaiting L2.
- Tenant app caches the last feed page and saved listings for offline viewing.

### 13.3 Backend modules

```
apps/api
  src/modules/
    auth/ users/ devices/
    areas/ landlords/ properties/ mandates/
    listings/ rooms/ shot-templates/ shots/ capture-sessions/
    verification/        # pipeline orchestration (Section 8.4)
      verifier.interface.ts
      providers/         # one file per AI provider
      phash/ recapture/ defects/
    media/               # upload URLs, transcoding callbacks, signed playback
    tours/ availability/ realtime/
    notifications/       # push, WhatsApp, SMS, email
    availability-checks/
    payments/            # Phase 2
    admin/ metrics/ audit/
```

### 13.4 `VisionVerifier` interface

```ts
interface VisionVerifier {
  name: string;
  version: string;
  verifyShot(input: {
    template: ShotTemplate;
    room: { type: RoomType; label: string };
    frames: { index: number; url: string }[]; // signed, short-lived
  }): Promise<VerificationResult>; // matches the JSON schema in 8.4.1
}
```

Implementations must: time out after 30 s, retry once on network error, never send personal data (no tenant or landlord details) to the model, and record token/cost usage per call.

### 13.5 Live tours

- On booking, create a video room ID. Tokens are issued by `/v1/tours/{id}/join` only within 10 minutes of the start time and only to the booked tenant and assigned agent.
- Agent publishes rear camera + mic; tenant publishes mic only by default.
- Quick requests and room changes travel over the provider's data channel **and** are persisted via the API (`tour_requests`).
- Adaptive bitrate; target 540p; fall back to audio + periodic stills if bandwidth < 300 kbps.
- Recording is **off** by default. If enabled later, both parties must consent in the app before the call starts.

---

## 14. Non-functional requirements

| Area | Requirement |
|---|---|
| Devices | Android 9+ (primary), iOS 15+; usable on a 3 GB RAM Android phone |
| App size | < 60 MB install (includes the on-device model) |
| Feed performance | First posts visible < 3 s on a 3G connection; images progressive; thumbnails < 60 KB |
| Data saving | Videos never autoplay on mobile data by default; "Data saver" mode serves 360p |
| Capture | L1 checks at ≥ 15 fps on target device; battery use < 15% per hour of capture |
| Verification | 95% of shots verified (L2) within 60 s of upload completing |
| Live tours | Call connects < 5 s; usable at 500 kbps |
| API | p95 < 300 ms for read endpoints |
| Availability | 99.5% monthly |
| Accessibility | WCAG 2.1 AA for web; 44 px touch targets; screen-reader labels on all controls |
| Localisation | English at launch; strings externalised so Twi, Ga, Ewe and Dagbani can be added later |

---

## 15. Security and privacy

- TLS everywhere; HSTS on web.
- Phone OTP login; no passwords for tenants and agents. Admin console: SSO + TOTP 2FA.
- RBAC enforced server-side on every endpoint; agents can only see their own landlords, listings and tours.
- ID numbers encrypted at the application layer (AES-256-GCM, keys in a KMS). ID images, if collected, in a separate private bucket.
- Media buckets private; playback via short-lived signed URLs.
- Exact property location shown to tenants only after a booking `[DECISION]`; approximate (area-level) before.
- Rate limits on OTP, booking, messaging; abuse reporting on messages.
- Audit log for every admin action and every listing status change.
- No personal data sent to AI providers; frames only, without faces where possible (blur any detected faces before sending `[DECISION]`).
- Data retention: rejected shots deleted after 90 days; capture GPS tracks kept for 2 years for dispute evidence `[DECISION]`; users can export and delete their data.
- Dependency and container scanning in CI; quarterly external penetration test before public launch.

---

## 16. Analytics and pilot metrics

Track events (`events` table + PostHog) with these names:

| Event | Key props |
|---|---|
| `feed_viewed` | area, filters |
| `post_slide_viewed` | listing_id, slide_index, room |
| `listing_opened` | listing_id, source (feed/map/share) |
| `room_tab_opened` | listing_id, room |
| `listing_saved` / `listing_shared` | listing_id, channel |
| `tour_booked` | listing_id, kind, lead_time_h |
| `tour_completed` | tour_id, duration_s, requests_count |
| `tour_outcome` | tour_id, outcome, reason |
| `in_person_visit_booked` | listing_id |
| `reservation_made` | listing_id |
| `let_confirmed` | listing_id, days_live |
| `shot_captured` | template, l1_pass, attempts |
| `shot_verified` | template, decision, reason_code, latency_s |
| `listing_submitted` / `listing_published` | listing_id, shots, defects |
| `availability_check_answered` | listing_id, response, latency_h |

**Pilot dashboard (admin) must show:**
1. Live listings, by area.
2. Live tours booked and completed per week.
3. **In-person trips per let** (target: ≤ 2).
4. **Days from listing live to let.**
5. **Estimated tenant savings** vs. the informal baseline (viewing fees avoided + agent fee difference), using baseline values from config `[CONFIG]`.
6. Defects disclosed per listing.
7. AI first-time pass rate per shot template; reviewer agreement with AI decisions.
8. Agent performance and tenant ratings.
9. Availability check response rate; stale listings removed.

These numbers are the core of the pitch at the Africa Real Estate Festival (AREF) 2027. The pitch is about Ghana: Ghanaian tenants, landlords, agents and regulators.

---

## 17. Legal and compliance (Ghana)

Get advice from a Ghanaian lawyer before public launch. Build the product so these can be enforced by configuration.

| Topic | Law / body | Product implication |
|---|---|---|
| Rent advance | Rent Act, 1963 (Act 220): advance rent limited to 6 months | Default advance options 1–6 months; any value above 6 shows a warning or is blocked `[DECISION]`. Never advertise advances above the legal limit as standard |
| Agent licensing | Real Estate Agency Act, 2020 (Act 1047); Real Estate Agency Council | Every agent record stores licence number and expiry; expired licence → agent suspended from creating listings and running tours |
| Personal data | Data Protection Act, 2012 (Act 843); Data Protection Commission | Register RentEasy as a data controller; privacy notice; consent capture; data export/deletion; Section 15 |
| Payments / holding funds | Payment Systems and Services Act, 2019 (Act 987); Bank of Ghana | Do not hold tenants' rent on RentEasy's own account. Use a licensed provider's split payments or direct payment to the landlord |
| Foreign-currency pricing | Bank of Ghana foreign-exchange rules | Prices shown and charged in GHS only |
| Rent disputes | Rent Control Department | Provide exportable evidence packs (listing media, mandate, messages, tour logs) for a dispute |
| Consumer protection | — | Listing must match reality; "Report a problem with this listing" on every listing |

---

## 18. Delivery plan

### Phase 0 — Foundations (weeks 1–3)
- Monorepo (`apps/mobile`, `apps/web`, `apps/api`, `packages/ui`, `packages/types`), CI, environments (dev, staging, prod).
- Auth (phone OTP), roles, device enrolment.
- Database schema (Section 10) with migrations and seed data (Kumasi areas, shot templates v1).
- Design tokens and base components.
- Apply for WhatsApp Business Platform access and SMS sender ID.
- `[DECISION]` items in Section 13.1 settled.

### Phase 1 — Pilot MVP (weeks 4–14)
1. **Agent capture** (weeks 4–9): landlord → property → mandate → room plan → guided capture with L1 checks → resumable upload → integrity signing.
2. **Verification** (weeks 6–10): L2 pipeline, agent real-time results, defect confirmation, admin review queue, publish gates.
3. **Tenant app** (weeks 7–12): onboarding, feed, listing detail, map, saves, share links.
4. **Live tours** (weeks 9–13): availability, booking, reminders, call with quick requests and room strip, feedback.
5. **Ops** (weeks 10–14): availability checks via WhatsApp/SMS, pilot dashboard, agent performance.
6. **Hardening** (weeks 13–14): performance on target devices, security review, crash-free rate ≥ 99%.

Pilot launch: 3–5 agents, 100–200 listings in Ayeduase, Kotei and Bomso (Kumasi).

### Phase 2 — Transactions (weeks 15–24)
Reservations and Paystack payments; landlord invoicing; receipts; disputes module; landlord WhatsApp self-service (confirm availability, see enquiries); second Ghanaian city (Accra).

### Phase 3 — Scale (after week 24)
360° walk-throughs (consumer 360 camera; panorama viewer with room-to-room hotspots); custom on-device model trained on verified shots; developer accounts for new-build lease-up; corporate relocation accounts; more Ghanaian cities (Tema, Takoradi, Cape Coast, Tamale, Ho, Sunyani).

---

## 19. Acceptance criteria (Phase 1)

### Capture and verification
- [ ] An agent cannot record any shot unless GPS accuracy ≤ 25 m and the device is within the property geofence.
- [ ] An agent cannot attach media from the gallery anywhere in the app.
- [ ] For a bathroom, the app generates shots W1–W6 automatically and blocks submission until each is verified, approved, or marked not applicable with a reviewer-approved reason.
- [ ] A dark shot (mean luminance < 60) cannot be captured; the agent sees "Too dark. Switch on the light."
- [ ] A W3 (toilet + flush) video showing a sink instead of a toilet is rejected by L2 with a clear reason within 60 s of upload.
- [ ] A photo of a laptop screen showing a toilet is rejected as screen recapture.
- [ ] A shot reused from another property's listing is flagged for review.
- [ ] Every AI-detected possible defect must be tagged or dismissed before submission.
- [ ] Capture continues offline; queued shots upload automatically on reconnection without loss.
- [ ] Every shot stores a signed manifest that the server verifies.

### Listings
- [ ] A listing without a signed mandate cannot be submitted.
- [ ] A listing goes live only after reviewer approval.
- [ ] A landlord replying "2" (No) to an availability check pauses the listing within 1 minute.
- [ ] No reply within 48 h pauses the listing and creates a task for the agent.

### Tenant
- [ ] The feed shows only live listings, newest verified first, filtered by area and type.
- [ ] Opening a listing shows every room as a tab with all its shots; videos play via HLS.
- [ ] The cost block always shows viewing fee "Free" and the RentEasy fee from config.
- [ ] Sharing a listing to WhatsApp produces a link that opens the listing in the app (or web if not installed).

### Live tours
- [ ] A tenant can book a 15-minute live tour from slots generated from the agent's availability.
- [ ] Both parties receive reminders 24 h and 30 min before.
- [ ] During the call, a tenant's quick request appears on the agent's screen within 2 s.
- [ ] The agent's room selection updates the tenant's room strip within 2 s.
- [ ] After the call, the tenant is asked for a rating and an outcome.

---

## 20. Testing

- **Unit tests** for every L1 check (fixtures: sharp/blurry, dark/bright, level/tilted images).
- **Verification test set:** at least 30 labelled examples per shot template (pass and fail) captured during Phase 0/1; the L2 pipeline must reach ≥ 90% agreement with human labels before the pilot opens to the public `[CONFIG target]`.
- **Integration tests** for capture → upload → verify → review → publish.
- **Device lab:** at least 3 mid-range Android phones popular in Ghana and 1 iPhone; test on throttled 3G.
- **Field tests:** agents capture 10 real properties before pilot launch; track time per property (target ≤ 45 minutes for a chamber & hall).
- **Load test:** 500 concurrent feed users; 50 concurrent capture uploads; 20 concurrent live tours.

---

## 21. Open decisions

| # | Decision | Owner | Default if not decided |
|---|---|---|---|
| 1 | RentEasy fees: tenant fee, landlord fee, or both; amounts | Product owner | Placeholder `[YOUR FEE]`, collected manually in pilot |
| 2 | Advance above 6 months: block, warn, or allow | Product owner + lawyer | Warn |
| 3 | Exclusive landlord mandate and duration | Product owner | 60 days exclusive |
| 4 | Vision AI provider | Tech lead | Choose after testing 2 providers on the verification test set |
| 5 | Live video provider (LiveKit or Agora) | Tech lead | LiveKit Cloud |
| 6 | Maps provider | Tech lead | Google Maps |
| 7 | Hosting region | Tech lead | AWS af-south-1 |
| 8 | Exact address visible before booking? | Product owner | No; area-level only |
| 9 | Portrait or landscape capture | Product owner | Portrait |
| 10 | Face blurring before AI calls | Tech lead | Yes |
| 11 | GPS track retention period | Product owner + lawyer | 2 years |
| 12 | Refund rules for reservations | Product owner | As proposed in Section 12 |

---

## 22. Glossary

| Term | Meaning |
|---|---|
| Advance | Rent paid upfront for several months; legally limited to 6 months under Act 220 |
| Chamber & hall | A bedroom plus a living room, common rental unit in Ghana |
| Self-contain | A unit with its own bathroom and kitchen |
| Mandate | Written agreement between landlord and RentEasy to market a property |
| Shot template | Definition of one required photo or video: what, how, and what AI checks |
| L1 / L2 / L3 | Device checks / server AI verification / human review |
| Live tour | Video call where the agent walks the property for the tenant |
| Geofence | Allowed radius around the property's GPS point for capture |
| pHash | Perceptual hash used to detect reused images |
| REAC | Real Estate Agency Council (Ghana) |
| MoMo | Mobile Money |
| AREF | Africa Real Estate Festival |

---

*End of builder specification.*
