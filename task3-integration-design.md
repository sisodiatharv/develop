# Task 03 — Integration Design (Written)

## Architecture

The form should NOT post directly to HubSpot's native embed or a Zapier/Make webhook. It should post to a lightweight backend endpoint (a serverless function — Vercel/Cloudflare Worker is fine, no dedicated server needed) that I own and control. That function is the orchestrator:

1. **Write first, integrate second.** The instant the form is submitted, the lead is written to a small durable store (a Postgres/Supabase table, or even a queue) *before* any third-party API is called. This decouples "the patient's submission succeeded" from "HubSpot/Karix responded successfully."
2. **HubSpot — direct API call, not native embed.** I call the Contacts API directly. First a **search** call filtering by the `phone` property (HubSpot's default dedup is on email, and OrthoNow isn't collecting email — see failure point below). If a contact with that phone exists, `PATCH` it; otherwise `POST` to create, setting Name, Phone, Clinic Preference, Source = "Google Ads – Consultation Landing Page", Lead Status = "New Enquiry."
3. **WhatsApp — Karix API call, fired asynchronously right after the HubSpot write**, not chained to wait on it. It shouldn't block on HubSpot succeeding.
4. **Google Ads conversion** doesn't need the backend at all — it's already covered by the `consultation_form_submitted` dataLayer push firing client-side on the thank-you state (from Task 2), which GTM's Google Ads conversion tag listens for directly.

I'm picking a direct API call over Zapier/Make because of the 2-minute WhatsApp SLA: webhook-based automation tools have polling/queue latency (some triggers on these platforms run on 5–15 minute polling intervals depending on plan tier), and the phone-dedup search-then-write logic is awkward to express reliably in a no-code branch. A direct call gives sub-second control and no per-task pricing at OrthoNow's expected lead volume across 9 clinics.

## Biggest Failure Point

The orchestration function itself is a single point of failure — if it calls HubSpot and that call times out or errors, the lead can silently vanish if nothing was persisted first. That's why step 1 above (write to a durable store before calling anything) matters: if HubSpot or Karix fails or rate-limits, a retry worker with exponential backoff re-attempts from the stored record, and after N failed retries it alerts a human (Slack webhook) instead of losing the lead.

The dedup trap specifically: **HubSpot's default deduplication is by email, and this form has no email field.** Without an explicit phone-based search-before-write, every resubmission creates a duplicate contact, fragmenting lead history across clinics. If two patients submit with the same phone but different names (common in Indian healthcare — a spouse or adult child booking on a shared family number), I would not silently overwrite the existing name. Instead: update Clinic Preference/Source/Lead Status on the existing contact, but log the new name as a timeline note/task on that contact and flag it for manual review, rather than assume it's the same person.

## What Could Break the 2-Minute WhatsApp SLA

Karix API downtime or rate limiting, cold-start latency on the serverless function, or a WhatsApp template message falling outside Meta's approved 24-hour session window (requiring a pre-approved template rather than free-form text). Monitoring: log a timestamp at form-submit and at Karix API response for every lead, alert if the gap exceeds ~90 seconds, and track daily % of leads sent within SLA on a dashboard — treating repeated breaches as an incident, not a metric to check occasionally.

---

## Direct Answer: Same Phone Number, Different Names

**Q: If two patients submit with the same phone number but different names, what happens in your setup?**

The system does not overwrite the existing contact's name. The exact sequence:

1. On submission, my backend calls the HubSpot Contacts Search API filtering on `phone = {submitted number}`.
2. A match is found (existing contact, different name on file).
3. I update the fields that are safe to overwrite regardless of who's calling — `Clinic Preference`, `Source`, `Lead Status` (reset to "New Enquiry" since it's a fresh intent signal) — but I do **not** touch the `Name` property.
4. The new name from this submission is logged as a **note/timeline entry** on that contact (e.g. "New enquiry received under name: Priya Sharma, differs from contact name on file: Rajesh Sharma") and the contact is tagged for manual review by the clinic ops team.
5. Reasoning: in Indian healthcare lead gen, a shared phone number across family members submitting on behalf of each other is common — an elderly parent's knee pain enquiry submitted by their child, for instance. Treating this as "the same person, just update the name" corrupts the record; treating it as "definitely a different person, create a duplicate contact" breaks phone-based dedup and lets the same household fragment across multiple contact records. Flagging it as a note for a human to resolve is the only option that doesn't guess wrong in either direction.

This is also why Lead Status resets to "New Enquiry" on every submission regardless of match — a second enquiry from the same phone number is still a live lead worth calling, even though the CRM record itself doesn't fork into a duplicate.
