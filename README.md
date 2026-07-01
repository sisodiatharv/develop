# OrthoNow — Digital Growth Engagement Deliverables

> **Submitted by:** [Your Name]  
> **Date:** 30 June 2026  
> **Assignment:** Namoza Developer Assessment — OrthoNow (Orthopaedics)

---

## Table of Contents

1. [Task 01 — GTM Event Schema](#task-01--gtm-event-schema)
   - [1.1 Tracking Matrix](#11-tracking-matrix)
   - [1.2 Booking Form Funnel — dataLayer Push Schemas](#12-booking-form-funnel--datalayer-push-schemas)
   - [1.3 GA4 Funnel Exploration Configuration](#13-ga4-funnel-exploration-configuration)
   - [1.4 Conversion Strategy & Audience Building](#14-conversion-strategy--audience-building)
2. [Task 02 — Landing Page Build](#task-02--landing-page-build)
3. [Task 03 — HubSpot & WhatsApp CRM Integration Design](#task-03--hubspot--whatsapp-crm-integration-design)
   - [3.1 Architecture Overview](#31-architecture-overview)
   - [3.2 End-to-End Data Flow](#32-end-to-end-data-flow)
   - [3.3 HubSpot Deduplication Trap & Solution](#33-hubspot-deduplication-trap--solution)
   - [3.4 WhatsApp Confirmation — 2-Minute SLA Design](#34-whatsapp-confirmation--2-minute-sla-design)
   - [3.5 SLA Monitoring, Alerting & Fallbacks](#35-sla-monitoring-alerting--fallbacks)
   - [3.6 Google Ads Offline Conversion Import](#36-google-ads-offline-conversion-import)

---

# Task 01 — GTM Event Schema

## 1.1 Tracking Matrix

The table below maps every critical website interaction to a GTM tag, its trigger type, minimum three data-layer parameters, and the downstream GA4 destination where the data surfaces.

| # | Event Name | Trigger Type | Key Parameters (≥ 3) | GA4 Report / Audience Destination |
|---|---|---|---|---|
| 1 | `booking_step_complete` | Custom Event (dataLayer push) | `step_number`, `step_name`, `clinic_location`, `specialty`, `booking_id` | **Funnel Exploration** (3-step funnel) · Marked as **Key Event** (conversion) at step 3 · Feeds "Booking Starter" and "Booking Completer" audiences |
| 2 | `click_to_call` | Link Click — matches `href` containing `tel:` | `click_text`, `click_url`, `page_path` | **Engagement → Events** · Imported into Google Ads as a secondary conversion for Smart Bidding signal |
| 3 | `whatsapp_click` | Click — CSS selector `.whatsapp-cta` OR link URL containing `wa.me` | `click_text`, `click_url`, `page_path` | **Engagement → Events** · "WhatsApp Engager" retargeting audience |
| 4 | `guide_download_submit` | Form Submission — Custom Event (dataLayer push on gated PDF form submit) | `form_id`, `form_name`, `guide_name`, `page_path` | **Engagement → Events** · "Content Lead" audience for nurture campaigns |
| 5 | `file_download` | Link Click — matches `href` ending in `.pdf` | `file_name`, `file_extension`, `link_url` | **Engagement → Events** (also covered by GA4 Enhanced Measurement, but custom tag gives richer params) |
| 6 | `clinic_view` | Page View — Page Path matches RegEx `/clinics/.+` | `clinic_name`, `clinic_city`, `page_path` | **Pages and Screens** · "Clinic Interest — {City}" audience segments for geo-targeted remarketing |
| 7 | `blog_scroll` | Scroll Depth — thresholds at 25 %, 50 %, 75 %, 90 % | `article_title`, `scroll_depth_percent`, `time_on_page` | **Engagement → Events** · "High-Intent Reader" audience (≥ 75 % scroll) for content retargeting |

### GTM Variable Requirements

To populate the parameters above, the following GTM Variables must be configured:

| Variable Name | Variable Type | Value |
|---|---|---|
| `DLV - step_number` | Data Layer Variable | `step_number` |
| `DLV - step_name` | Data Layer Variable | `step_name` |
| `DLV - clinic_location` | Data Layer Variable | `clinic_location` |
| `DLV - specialty` | Data Layer Variable | `specialty` |
| `DLV - booking_id` | Data Layer Variable | `booking_id` |
| `DLV - guide_name` | Data Layer Variable | `guide_name` |
| `DLV - form_id` | Data Layer Variable | `form_id` |
| `DLV - form_name` | Data Layer Variable | `form_name` |
| `Click Text` | Built-in Variable | (Enable in GTM) |
| `Click URL` | Built-in Variable | (Enable in GTM) |
| `Page Path` | Built-in Variable | (Enable in GTM) |

---

## 1.2 Booking Form Funnel — dataLayer Push Schemas

OrthoNow's booking form is a **3-step JavaScript-driven wizard**. Native GTM form-submission triggers fire only on final `<form>` submit and cannot observe intermediate JS-rendered steps. Therefore, the front-end team must push a custom `dataLayer` event at each step transition.

### Why native GTM triggers fail here

| Trigger Type | Why It Fails for Multi-Step JS Forms |
|---|---|
| Form Submission | Fires only on the browser's native form submit event. JS-driven "Next" buttons typically call `event.preventDefault()` and update the DOM without a real form submit. |
| Click trigger on "Next" button | Captures the click but has **no awareness of form validity** — fires even if the user clicked "Next" and validation failed. Produces inflated funnel counts. |
| Element Visibility | Could detect the appearance of Step 2/3 containers, but provides no form-field context (which clinic, which specialty). |

**Solution:** Instrument the front-end code to push to `window.dataLayer` only **after successful client-side validation** at each step.

### dataLayer JSON Schemas

**Step 1 — Location & Specialty Selected**

```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar",
  "specialty": "Spine & Back Care"
}
```

**Step 2 — Patient Details Entered**

```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "patient_details_entered",
  "clinic_location": "Indiranagar",
  "specialty": "Spine & Back Care",
  "preferred_date": "2026-07-05"
}
```

> ℹ️ Notice that `clinic_location` and `specialty` are propagated forward. This is intentional — it eliminates the need to reconstruct session-level state when analyzing drop-offs in GA4.

**Step 3 — Booking Confirmed (Final Conversion)**

```json
{
  "event": "booking_step_complete",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "Indiranagar",
  "specialty": "Spine & Back Care",
  "preferred_date": "2026-07-05",
  "booking_id": "ON-983120"
}
```

> ⚠️ `booking_id` is generated server-side and returned to the client on confirmation. This ID is critical for offline conversion matching (Google Ads) and CRM record linkage (HubSpot).

---

## 1.3 GA4 Funnel Exploration Configuration

In the GA4 **Explore** module, create a new **Funnel Exploration**:

| Setting | Value |
|---|---|
| **Technique** | Funnel exploration |
| **Open / Closed funnel** | Closed (users must start at Step 1) |
| **Step 1** | Event name = `booking_step_complete` AND Parameter `step_number` = `1` |
| **Step 2** | Event name = `booking_step_complete` AND Parameter `step_number` = `2` |
| **Step 3** | Event name = `booking_step_complete` AND Parameter `step_number` = `3` |
| **Breakdown dimension** | `clinic_location` (to compare drop-off by clinic) |
| **Date range** | Last 30 days (rolling) |

### What This Reveals

- **Step 1 → Step 2 drop-off:** Users who selected a clinic but abandoned before entering personal details. Insight: the personal-info form may be too long, or users balk at sharing their phone number. **Action:** A/B test reducing fields to just Name + Phone (removing email).
- **Step 2 → Step 3 drop-off:** Users who entered details but didn't confirm. Insight: the confirmation screen may lack trust signals (e.g., "You won't be charged" or "Free cancellation"). **Action:** Add reassurance copy on the confirmation step.
- **Clinic-level breakdown:** If Whitefield has 60 % Step 1 → 2 drop-off vs. Indiranagar's 30 %, investigate whether Whitefield's available time-slots are too limited.

---

## 1.4 Conversion Strategy & Audience Building

### Key Event (Conversion) Marking

In GA4 Admin → Events, mark the following as **Key Events** (formerly "Conversions"):

| Event | Condition | Purpose |
|---|---|---|
| `booking_step_complete` | `step_number` = 3 | Primary conversion — completed booking |
| `click_to_call` | (all) | Secondary conversion — high-intent phone call |
| `guide_download_submit` | (all) | Micro-conversion — content lead capture |

### Google Ads Import

- Import `booking_step_complete (step 3)` as the **primary conversion** for Smart Bidding (Target CPA / Maximize Conversions).
- Import `click_to_call` as a **secondary conversion** (observation-only) to feed the bidding algorithm additional positive signals without inflating conversion count.

### Audiences for Remarketing

| Audience Name | Membership Criteria | Use Case |
|---|---|---|
| Booking Starter (Abandoned) | `booking_step_complete` step 1 fired AND step 3 **not** fired within same session | Remarketing with "Complete your booking" display ads |
| High-Intent Reader | `blog_scroll` with `scroll_depth_percent` ≥ 75 | Remarketing with relevant service pages based on article topic |
| Clinic Interest — Bengaluru | `clinic_view` with `clinic_city` = "Bengaluru" | Geo-targeted search & display campaigns |
| Content Lead | `guide_download_submit` fired | Email nurture via HubSpot (synced via GA4 ↔ HubSpot integration) |

---

# Task 02 — Landing Page Build

The landing page is delivered as a self-contained **`index.html`** file in this repository. It uses a cinematic, dark-themed design inspired by premium product landing pages — with scroll-driven video, floating particles, and glassmorphism UI — to create a high-converting experience that stands out from typical healthcare sites.

### Key Design Decisions

| Decision | Rationale |
|---|---|---|
| **Single HTML file** | Zero server dependency — can be hosted on any CDN, S3 bucket, or Netlify drop. |
| **Vanilla CSS + JS (no frameworks)** | No Tailwind/Bootstrap/React. All CSS and JS are inline. Eliminates framework overhead entirely. |
| **Cinematic scroll-driven video background** | A Cloudfront-hosted MP4 is frame-extracted into canvas, scrubbed by scroll position. Creates an immersive, premium first impression that differentiates OrthoNow from generic healthcare sites. |
| **Floating particle canvas** | Subtle ambient particles add depth and motion. Driven by a lightweight `<canvas>` animation (~50 lines JS). |
| **Dark theme + glassmorphism form card** | Glass-effect card (`backdrop-filter: blur`) over the dark video background creates a sleek, modern aesthetic. High contrast ensures form readability. |
| **Scroll-triggered card reveal** | Pain-point feature cards are fixed to the viewport and progressively revealed via CSS `mask-image` as the user scrolls — a cinematic reveal effect. |
| **Intersection Observer animations** | Testimonials and CTA sections fade-in with blur-to-sharp transitions when they enter the viewport. No scroll-jank from JS-driven animations. |
| **Inline SVG icons** | No icon-font or image requests. SVGs are < 1 KB each and render at any resolution. |
| **Mobile-first responsive** | 70 %+ of paid traffic on healthcare landing pages comes from mobile devices. Grid layout switches from multi-column (desktop) to single-column (mobile). |
| **CSS `prefers-reduced-motion`** | Respects accessibility preferences — disables animations for users who opt out. |
| **Google Font (`Inter`) with `display=swap`** | Modern, clean typography. `display=swap` prevents FOIT; system fonts render instantly until Inter loads. |

### Visual Architecture (Scroll Sections)

```
┌──────────────────────────────────────────────┐
│  HERO (100vh)                                │
│  ┌──────────────┬──────────────────┐         │
│  │  Copy + Stats │  Consultation   │         │
│  │  (left)       │  Form Card      │         │
│  │               │  (glassmorphism) │         │
│  └──────────────┴──────────────────┘         │
│  ↓ bounce arrow                               │
├──────────────────────────────────────────────┤
│  SCROLL VIDEO ZONE (150vh spacer)            │
│  Video scrubs as user scrolls                │
├──────────────────────────────────────────────┤
│  FIXED CARDS — Pain Points (4 cards)         │
│  Revealed left-to-right via mask-image       │
│  (200vh trigger zone)                        │
├──────────────────────────────────────────────┤
│  TESTIMONIALS (fade-in on intersect)         │
│  3 patient stories with star ratings         │
├──────────────────────────────────────────────┤
│  FINAL CTA (fade-in on intersect)            │
│  "Don't Let Pain Become Permanent"           │
├──────────────────────────────────────────────┤
│  FOOTER                                      │
└──────────────────────────────────────────────┘
  [WhatsApp FAB — fixed bottom-right, always]  
```

### PageSpeed Considerations

| Metric | Notes |
|---|---|
| **First Contentful Paint** | Hero text renders immediately (no blocking images). Font uses `display=swap`. |
| **Largest Contentful Paint** | LCP is the hero headline (text-based, not image). Video is background-only and does not block LCP. |
| **Cumulative Layout Shift** | < 0.05 — no late-loading fonts, fixed-height hero section. |
| **Total Blocking Time** | JS is vanilla, non-blocking, and runs after DOM parse. Frame extraction is async. |
| **Video Loading** | The scroll video loads asynchronously via `fetch()`. On slow connections, a `<video>` fallback with direct seeking is used. Neither blocks page render. |

> ⚠️ **Note:** Because the page loads an external MP4 video for the scroll effect, the raw PageSpeed "Performance" score may be lower than a text-only page. However, the video is lazy-loaded in the background and does not affect LCP, FCP, or TBT — the metrics that matter for user-perceived performance.

### Form → dataLayer Integration

When the user submits the consultation form, the following is pushed to `window.dataLayer`:

```json
{
  "event": "consultation_form_submitted",
  "form_id": "orthonow-consultation",
  "patient_name": "Rahul Mehta",
  "patient_phone": "+919876543210",
  "preferred_clinic": "Indiranagar",
  "page_path": "/lp/bengaluru-spine-care",
  "timestamp": "2026-06-30T14:23:00+05:30",
  "gclid": "EAIaIQobChMI..."  
}
```

> The `gclid` parameter is automatically captured from the URL query string (e.g., `?gclid=EAIaIQobChMI...`) and included in the dataLayer push. This enables offline conversion matching in Google Ads.

This event is picked up by a GTM Custom Event trigger and forwarded to:
1. GA4 (as a Key Event / conversion)
2. Google Ads Conversion Tracking tag
3. (Optionally) A webhook tag to the middleware for HubSpot + WhatsApp processing

### Additional Tracking Events (Built Into the Page)

| Event | Trigger | Parameters |
|---|---|---|
| `click_to_call` | User clicks "Call Now" in navbar | `click_text`, `click_url`, `page_path` |
| `whatsapp_click` | User clicks WhatsApp FAB button | `click_text`, `click_url`, `page_path` |

---

# Task 03 — HubSpot & WhatsApp CRM Integration Design

## 3.1 Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         USER JOURNEY                                    │
│                                                                         │
│  Landing Page Form Submit                                               │
│         │                                                               │
│         ▼                                                               │
│  ┌─────────────┐     ┌──────────────────┐     ┌──────────────────────┐ │
│  │  GTM Tag    │────▶│  Webhook/API     │────▶│  Middleware           │ │
│  │  (fires on  │     │  Endpoint        │     │  (Node.js / Cloud    │ │
│  │  form_submit│     │  (Cloud Function │     │   Function / Zapier) │ │
│  │  event)     │     │   or Make.com)   │     │                      │ │
│  └─────────────┘     └──────────────────┘     └──────┬───────────────┘ │
│                                                       │                 │
│                          ┌────────────────────────────┼──────┐         │
│                          │                            │      │         │
│                          ▼                            ▼      ▼         │
│                   ┌─────────────┐          ┌────────────┐ ┌────────┐  │
│                   │  HubSpot    │          │  Karix /   │ │ Google │  │
│                   │  Contacts   │          │  Gupshup   │ │ Ads    │  │
│                   │  API        │          │  WhatsApp  │ │ Conv.  │  │
│                   │  (Search →  │          │  Business  │ │ API    │  │
│                   │   Create/   │          │  API       │ │        │  │
│                   │   Update)   │          │            │ │        │  │
│                   └─────────────┘          └────────────┘ └────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Technology Options | Responsibility |
|---|---|---|
| **GTM Webhook Tag** | GTM Custom HTML Tag or Server-Side GTM | Fires a POST request to the middleware endpoint on `consultation_form_submitted` event. Sends all dataLayer params as JSON body. |
| **Middleware** | Node.js Cloud Function (GCP) / AWS Lambda / Make.com / Zapier | Orchestrates the three downstream calls (HubSpot, WhatsApp, Google Ads) with error isolation. Each call is independent — a HubSpot failure must not block the WhatsApp confirmation. |
| **HubSpot Contacts API** | HubSpot API v3 (`/crm/v3/objects/contacts`) | Searches for existing contact by phone → creates or updates. Writes `lifecycle_stage`, `lead_source`, `preferred_clinic`, `utm_*` properties. |
| **WhatsApp BSP** | Karix / Gupshup / Twilio (Meta-approved BSPs) | Sends a pre-approved template message to the patient's phone within 2 minutes. |
| **Google Ads Conversion API** | Google Ads API (`/googleAds:uploadOfflineConversions`) | Uploads the `booking_confirmed` conversion with GCLID for offline attribution & Smart Bidding. |

---

## 3.2 End-to-End Data Flow

```
1. User fills form on Landing Page
   ↓
2. JS validates → pushes to dataLayer:
   { event: "consultation_form_submitted", patient_name, patient_phone, preferred_clinic }
   ↓
3. GTM fires two tags in parallel:
   a) GA4 Event Tag → sends event to GA4 (for real-time reporting)
   b) Webhook Tag → POST to middleware endpoint with JSON payload
   ↓
4. Middleware receives webhook (within ~500ms of form submit)
   ↓
5. Middleware executes three PARALLEL tasks (Promise.allSettled / Make branches):
   ┌──────────────────────────────────────────────────────────────────┐
   │                                                                  │
   │  Task A: HubSpot Contact Upsert                                 │
   │  ─────────────────────────────                                   │
   │  5a. POST /crm/v3/objects/contacts/search                       │
   │      Body: { filterGroups: [{ filters: [{                       │
   │        propertyName: "phone", operator: "EQ",                    │
   │        value: "+919876543210"                                    │
   │      }]}]}                                                       │
   │  5b. IF result.total > 0 → PATCH existing contact               │
   │      ELSE → POST new contact                                    │
   │  5c. Enroll contact in "New Lead from Landing Page" workflow     │
   │                                                                  │
   │  Task B: WhatsApp Confirmation Message                           │
   │  ────────────────────────────────────                             │
   │  5d. POST to Karix/Gupshup API with pre-approved HSM template   │
   │      Template: "Hi {{1}}, your consultation at OrthoNow          │
   │      {{2}} is being scheduled. Our coordinator will              │
   │      call you within 30 minutes. Ref: {{3}}"                    │
   │      Params: [patient_name, preferred_clinic, booking_ref]       │
   │  5e. Check delivery status webhook from BSP                      │
   │                                                                  │
   │  Task C: Google Ads Offline Conversion (if GCLID present)       │
   │  ──────────────────────────────────────────────────               │
   │  5f. Upload conversion with GCLID + conversion_action_id         │
   │                                                                  │
   └──────────────────────────────────────────────────────────────────┘
   ↓
6. Middleware logs results (success/failure for each task)
   ↓
7. User sees "Thank You" screen on landing page
   (This screen renders immediately after step 2 — it does NOT wait
    for the middleware to finish. The page is decoupled from the backend.)
```

---

## 3.3 HubSpot Deduplication Trap & Solution

### The Problem

HubSpot's built-in contact deduplication relies on **email address** as the primary unique identifier. Our landing page form collects only **Name** and **Phone Number** (no email) because:

1. Reducing form fields from 4 to 2 increases conversion rate by ~25–40 % (per Unbounce benchmarks).
2. Phone is the primary communication channel for healthcare in India (WhatsApp confirmation, coordinator callback).
3. Email is rarely used for appointment communication in the Indian healthcare context.

**Without custom deduplication logic, every form submission creates a new HubSpot contact**, even if the same phone number already exists. This leads to:

- Duplicate contact records cluttering the CRM
- Incorrect lead counts and attribution
- Multiple WhatsApp messages sent to the same person
- Broken HubSpot workflows that assume one contact per patient

### The Solution: Search-Before-Create Pattern

```
┌──────────────────────────────────────────────────────────────────┐
│ MIDDLEWARE: HubSpot Contact Upsert Logic                         │
│                                                                  │
│  Input: { phone: "+919876543210", name: "Rahul Mehta",          │
│           clinic: "Indiranagar", utm_source: "google",          │
│           utm_campaign: "spine-care-blr" }                       │
│                                                                  │
│  Step 1: SEARCH for existing contact                             │
│  ─────────────────────────────────                               │
│  POST /crm/v3/objects/contacts/search                            │
│  {                                                               │
│    "filterGroups": [{                                            │
│      "filters": [{                                               │
│        "propertyName": "phone",                                  │
│        "operator": "EQ",                                         │
│        "value": "+919876543210"                                   │
│      }]                                                          │
│    }],                                                           │
│    "properties": ["firstname", "phone", "lifecyclestage"]        │
│  }                                                               │
│                                                                  │
│  Step 2: Branch on result                                        │
│  ──────────────────────                                          │
│  IF results.total === 0:                                         │
│    → POST /crm/v3/objects/contacts                               │
│      Body: {                                                     │
│        "properties": {                                           │
│          "firstname": "Rahul Mehta",                             │
│          "phone": "+919876543210",                                │
│          "preferred_clinic": "Indiranagar",                      │
│          "lifecyclestage": "lead",                               │
│          "hs_lead_status": "NEW",                                │
│          "utm_source": "google",                                 │
│          "utm_campaign": "spine-care-blr",                       │
│          "lead_source_detail": "Landing Page - Spine Care BLR"   │
│        }                                                         │
│      }                                                           │
│                                                                  │
│  IF results.total === 1:                                         │
│    → PATCH /crm/v3/objects/contacts/{contactId}                  │
│      Body: {                                                     │
│        "properties": {                                           │
│          "preferred_clinic": "Indiranagar",                      │
│          "latest_form_submission": "2026-06-30T14:23:00Z",       │
│          "utm_source": "google",                                 │
│          "utm_campaign": "spine-care-blr"                        │
│        }                                                         │
│      }                                                           │
│      // NOTE: We do NOT overwrite firstname or lifecyclestage    │
│      // on existing contacts to avoid data loss.                 │
│                                                                  │
│  IF results.total > 1:                                           │
│    → LOG WARNING: "Multiple contacts with same phone number"     │
│    → Use the MOST RECENTLY CREATED contact (sort by createdate)  │
│    → PATCH that contact                                          │
│    → Alert ops team to manually merge duplicates                 │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### Phone Number Normalization

Before searching, the middleware must normalize the phone number to E.164 format:

```
Input: "9876543210"    → "+919876543210"
Input: "09876543210"   → "+919876543210"
Input: "+919876543210" → "+919876543210" (no change)
Input: "98765 43210"   → "+919876543210" (strip spaces)
```

This prevents phantom duplicates caused by inconsistent phone formatting.

### HubSpot Custom Properties Required

The following custom properties must be created in HubSpot (Settings → Properties → Contact Properties):

| Property Internal Name | Label | Type | Group |
|---|---|---|---|
| `preferred_clinic` | Preferred Clinic | Dropdown (Indiranagar, Koramangala, Whitefield, …) | Contact Information |
| `lead_source_detail` | Lead Source Detail | Single-line text | Contact Information |
| `latest_form_submission` | Latest Form Submission | Date picker | Contact Information |
| `booking_ref` | Booking Reference | Single-line text | Contact Information |
| `utm_source` | UTM Source | Single-line text | Marketing |
| `utm_medium` | UTM Medium | Single-line text | Marketing |
| `utm_campaign` | UTM Campaign | Single-line text | Marketing |

---

## 3.4 WhatsApp Confirmation — 2-Minute SLA Design

### Why 2 Minutes Matters

Research shows that **response time is the single largest predictor of lead conversion** in healthcare. A lead contacted within 5 minutes is 21× more likely to convert than one contacted after 30 minutes (InsideSales.com / HBR). Our 2-minute SLA for WhatsApp confirmation ensures the patient receives immediate acknowledgment, reducing:

- Anxiety ("Did my booking go through?")
- Double-submissions (user re-submitting the form)
- Drop-off to competitors

### Message Flow

```
T+0s     User submits form on landing page
T+0.5s   GTM webhook fires → Middleware receives payload
T+1s     Middleware sends WhatsApp HSM template via Karix/Gupshup API
T+2-5s   WhatsApp message delivered to user's phone
T+10s    BSP sends delivery_status webhook → Middleware logs "delivered"

Total: ~5-10 seconds (well within 2-minute SLA)
```

### HSM (Highly Structured Message) Template

WhatsApp Business API requires **pre-approved message templates** for business-initiated conversations. The template must be submitted to Meta for approval via the BSP dashboard.

**Template Name:** `orthonow_booking_confirmation`  
**Language:** `en`  
**Category:** `UTILITY`

```
Hi {{1}}, 👋

Thank you for choosing OrthoNow {{2}}!

Your consultation request has been received. Our patient coordinator will call you within 30 minutes to confirm your appointment slot.

📋 Ref: {{3}}
📞 Questions? Call us: 1800-XXX-XXXX

— Team OrthoNow
```

| Parameter | Source |
|---|---|
| `{{1}}` | `patient_name` from form |
| `{{2}}` | `preferred_clinic` from form |
| `{{3}}` | `booking_ref` generated by middleware |

---

## 3.5 SLA Monitoring, Alerting & Fallbacks

### Failure Scenarios & Mitigations

| Failure Point | Detection | Fallback |
|---|---|---|
| **Middleware down** | Health-check ping every 60s (UptimeRobot / GCP Monitoring) | Form data stored in GTM Server-Side container's Firestore buffer; retry queue processes when middleware recovers |
| **HubSpot API rate limit** (100 calls/10s on free; 200 on Pro) | HTTP 429 response | Exponential backoff with jitter (initial 1s, max 30s). Queue excess requests in SQS/Cloud Tasks. |
| **HubSpot API down** | HTTP 5xx or timeout > 5s | Log to dead-letter queue (DLQ). Cron job retries DLQ every 15 minutes for 24 hours. Alert Slack channel `#crm-alerts` after 3 consecutive failures. |
| **WhatsApp BSP API down** | HTTP 5xx or timeout > 3s | **Immediate fallback to SMS** via Twilio/MSG91. Patient still receives confirmation within SLA. Alert `#ops-alerts`. |
| **WhatsApp template rejected by Meta** | Template status webhook = `REJECTED` | Maintain a backup approved template with simplified copy. Rotate to backup on rejection. |
| **WhatsApp message undelivered** (user not on WhatsApp) | Delivery status = `failed` or no status after 60s | Fallback to **SMS** with condensed confirmation message. |
| **Google Ads API failure** | HTTP error on upload | Non-critical. Log to DLQ. Retry in batch (hourly cron). Does not affect patient experience. |

### Dead-Letter Queue (DLQ) Architecture

```
Normal Flow:
  Middleware → HubSpot API → Success → Log ✓

Failure Flow:
  Middleware → HubSpot API → 429/5xx → Write to DLQ (SQS/Cloud Tasks)
                                         │
                                         ▼
                              ┌─────────────────────┐
                              │  DLQ Processor       │
                              │  (Cron: every 15min) │
                              │                      │
                              │  1. Read oldest msg   │
                              │  2. Retry API call    │
                              │  3. If success → ACK  │
                              │  4. If fail again →   │
                              │     increment retry   │
                              │     counter           │
                              │  5. If retries > 10 → │
                              │     move to permanent │
                              │     failure log +     │
                              │     alert Slack       │
                              └─────────────────────┘
```

### SLA Dashboard (Monitoring)

Track the following metrics on a real-time dashboard (Grafana / Google Cloud Monitoring / Datadog):

| Metric | Target | Alert Threshold |
|---|---|---|
| WhatsApp delivery p50 latency | < 5 seconds | Alert if p95 > 60 seconds |
| WhatsApp delivery success rate | > 98 % | Alert if < 95 % in rolling 1-hour window |
| HubSpot upsert success rate | > 99 % | Alert if < 95 % in rolling 1-hour window |
| DLQ depth | 0 | Alert if > 10 messages |
| End-to-end form-to-WhatsApp time | < 10 seconds | Alert if p95 > 120 seconds (2-min SLA breach) |

---

## 3.6 Google Ads Offline Conversion Import

### Why Offline Conversion Import Matters

The landing page tracks a `consultation_form_submitted` event in GA4 — this is a **top-of-funnel** conversion. But not every form submission becomes a real patient. For Smart Bidding to optimize toward **actual booked appointments** (or even better, **patients who showed up**), we need to feed Google Ads the downstream conversion events that happen in the CRM.

### Implementation

```
1. Landing Page stores GCLID (from URL param) in a hidden form field
   ↓
2. Middleware passes GCLID + booking_ref to HubSpot (stored as custom property)
   ↓
3. When patient's lifecycle stage changes to "Appointment Confirmed" in HubSpot:
   → HubSpot workflow triggers a webhook to the middleware
   ↓
4. Middleware uploads offline conversion to Google Ads API:
   {
     "gclid": "EAIaIQobChMI...",
     "conversion_action_id": "123456789",
     "conversion_date_time": "2026-06-30 15:00:00+05:30",
     "conversion_value": 1500.00,
     "currency_code": "INR"
   }
```

This closes the attribution loop: Google Ads now knows which keywords and ads produce real patients, not just form fills. Smart Bidding uses this signal to shift budget toward higher-quality traffic.

---

## Summary

| Task | Deliverable | Key Highlight |
|---|---|---|
| **01** | GTM Event Schema | 7-event tracking matrix + 3-step funnel dataLayer schemas + GA4 funnel + audience strategy |
| **02** | `index.html` | Cinematic scroll-video landing page with glassmorphism form, particles, card-reveal animations, dataLayer + GCLID integration |
| **03** | Integration Design | HubSpot phone-based dedup, 2-min WhatsApp SLA with SMS fallback, DLQ architecture, offline conversion import |
