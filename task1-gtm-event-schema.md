# Task 01 — GTM Event Schema (OrthoNow)

## 1. Event Schema

| Event Name | Trigger Type (GTM) | Key Parameters | GA4 Report / Audience it Feeds |
|---|---|---|---|
| `clinic_page_view` | Page View — Page Path trigger, RegEx matches `/clinics/.*` (fires on all 9 pages) | `clinic_name`, `clinic_city`, `clinic_id` | GA4 Pages & Screens report, segmented by `clinic_name`; feeds "Clinic Page Viewers – [City]" remarketing audience for Google Ads |
| `call_now_click` | Click — All Elements, Click Trigger fires when Click Classes contains `call-now-btn` OR Click URL starts with `tel:` | `click_location` (homepage / clinic_page / landing_page), `clinic_name` (blank if homepage), `phone_number` | GA4 Key Events (conversion); Google Ads phone-intent audience |
| `whatsapp_click` | Click — Just Links, Click URL contains `wa.me` | `page_location`, `clinic_name` (if applicable), `click_text` | GA4 Engagement > Events; "WhatsApp Intent" remarketing audience |
| `guide_form_submit` | Custom Event — dataLayer push fired by front-end on form submit (this is a gated PDF, so submit ≠ download) | `form_name: "patient_guide"`, `page_location`, `lead_source` | GA4 Key Events (soft lead conversion); "Guide Downloaders" nurture audience |
| `guide_pdf_download` | Auto-event — GTM built-in "File Download" trigger (file extension = pdf), fires only after gate is passed | `file_name`, `file_extension`, `link_url` | GA4 File Download report; validates gate → download completion rate |
| `booking_step_complete` (step 1) | Custom Event — dataLayer push, `event: booking_step_complete`, filtered where `step_number = 1` | `step_number`, `step_name`, `clinic_location`, `specialty` | GA4 Funnel Exploration — Step 1; feeds "Booking Started" audience |
| `booking_step_complete` (step 2) | Custom Event — same trigger, filtered where `step_number = 2` | `step_number`, `step_name`, `clinic_location`, `has_phone: true/false` (boolean flag only — never push raw phone/name into dataLayer/GA4) | GA4 Funnel Exploration — Step 2; identifies mid-funnel drop-off |
| `booking_step_complete` (step 3) | Custom Event — same trigger, filtered where `step_number = 3` | `step_number`, `step_name`, `clinic_location`, `specialty` | GA4 Funnel Exploration — Step 3 (client-side "confirm" click) |
| `appointment_booked` | Custom Event — dataLayer push fired only after the **backend** returns a successful booking response (not on client-side click alone) | `clinic_location`, `specialty`, `booking_id`, `days_to_appointment` (bucketed, e.g. "0-3", "4-7") | GA4 primary conversion (Key Event); **this is the event imported into Google Ads** |
| `blog_scroll_depth` | Scroll Depth trigger (native GTM trigger type), thresholds 25/50/75/90% | `percent_scrolled`, `article_title`, `article_category` | GA4 scroll engagement, feeds "Engaged Readers" content remarketing audience |

**Note on PII:** none of these events should ever push raw name/phone into the dataLayer — GA4 is not a PII-safe destination. Steps 2 and 3 use boolean/categorical flags instead of the actual field values.

---

## 2. Booking Funnel — Step-Level Drop-off Tracking

### Why this needs a custom dataLayer push, not a native GTM trigger

The booking form is a single-page, JS-driven multi-step component — there's no full page load or URL change between steps 1, 2, and 3. GTM has no native trigger type that can "see" a step transition inside a form like this (Form Submission and History Change triggers won't fire mid-form, and Click triggers alone can't tell you which step you're on). GTM only knows an event happened when something pushes it into `window.dataLayer`.

That means **the front-end developer has to instrument this, not GTM**. GTM is purely listening — it cannot detect the step change on its own. This is the actual brief for the front-end dev:

> On every "Next" / "Confirm" button click within the booking form, before advancing to the next step, push a `booking_step_complete` event to `window.dataLayer` with the step number, step name, and the non-PII context available at that point. Do this client-side, synchronously, before the DOM updates to show the next step — not after, and not on a debounce.

### DataLayer JSON — actual pushes per step

**Step 1 — location + specialty selected:**
```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "{{clinic name}}",
  "specialty": "{{specialty selected}}"
}
```

**Step 2 — contact details entered:**
```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "contact_details_entered",
  "clinic_location": "{{clinic name}}",
  "has_phone": true,
  "preferred_date_selected": true
}
```

**Step 3 — booking confirmed (client-side click):**
```json
{
  "event": "booking_step_complete",
  "step_number": 3,
  "step_name": "booking_confirmed_client_side",
  "clinic_location": "{{clinic name}}",
  "specialty": "{{specialty selected}}"
}
```

**Post-backend confirmation (the real conversion — fired separately after the API call succeeds, not from the click handler):**
```json
{
  "event": "appointment_booked",
  "clinic_location": "{{clinic name}}",
  "specialty": "{{specialty selected}}",
  "booking_id": "{{booking id from backend response}}",
  "days_to_appointment": "0-3"
}
```

I split step 3 (client click) from `appointment_booked` (server-confirmed) deliberately — a click on "Confirm" can still fail on the backend (slot taken, validation error, network drop). If we only tracked the client-side click as the conversion, we'd be reporting bookings that never actually happened, and Google Ads would optimise toward a false signal.

### GTM Setup

- One **Custom Event trigger** listening for `booking_step_complete`, firing a GA4 Event tag that maps `event` → GA4 event name `booking_step_complete`, and passes `step_number`, `step_name`, `clinic_location`, `specialty`/`has_phone` as event parameters (registered as GA4 custom dimensions).
- A second **Custom Event trigger** listening for `appointment_booked`, firing its own GA4 Event tag + the Google Ads conversion tag.

### GA4 Funnel Exploration

Build an open funnel:
1. Step 1: `booking_step_complete` where `step_number = 1`
2. Step 2: `booking_step_complete` where `step_number = 2`
3. Step 3: `booking_step_complete` where `step_number = 3`
4. Step 4 (optional, recommended): `appointment_booked`

GA4 will automatically compute step-to-step drop-off percentages. Breaking down by `clinic_location` or `specialty` at each step surfaces which clinic/specialty combination is losing the most people at step 2 — historically the phone-number-entry step is where healthcare forms bleed users, so I'd expect to watch that transition closely first.

---

## 3. Conversion Action to Import into Google Ads

**Import `appointment_booked` — not `call_now_click`, `whatsapp_click`, or `booking_step_complete` (step 1/2/3).**

Reasoning:
- **`call_now_click`** only tells you someone tapped a number — it doesn't confirm a call connected or that it was a real enquiry (accidental taps, browsing). Feeding this into Smart Bidding as the optimisation target will have the algorithm chase clicks, not patients.
- **`whatsapp_click`** has the same problem — it's a top-funnel intent signal, not a qualified lead.
- **`booking_step_complete` (any step, including step 3)** reflects client-side interaction only. Step 3 in particular can fire even when the backend booking fails, which would let Ads optimise toward form abandons that never converted.
- **`appointment_booked`** is the only event that's (a) gated behind a real name + phone + confirmed clinic/specialty/date, and (b) verified by a successful backend response. It's the cleanest bottom-funnel signal available from this schema, which is what Smart Bidding needs to actually find more patients rather than more clickers.

`call_now_click` and `whatsapp_click` are still worth keeping as **secondary/observation conversions** in Google Ads (not used for bidding) so the team can see assisted-conversion value without polluting the primary optimisation signal.
