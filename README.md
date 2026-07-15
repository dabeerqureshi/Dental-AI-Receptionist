# Smile Dental Clinic — n8n + Vapi Setup Guide

Two importable n8n workflows:

- `Smile_Dental_Check_Availability.json`
- `Smile_Dental_Book_Appointment.json`

## 1. Import into n8n

In your self-hosted n8n: **Workflows → Add workflow → ... menu (top right) → Import from File**, and import each JSON file separately. Do this for both files.

## 2. Fix a critical issue in your Vapi tool configs first

Both of your Vapi tool JSONs currently have:

```
"url": "https://www.vapi.ai"
```

That's wrong — it points back at Vapi itself, not at your n8n webhook. It must point to your **n8n instance's webhook URL** for each workflow. Corrected tool definitions are below (Section 5). Update `YOUR_N8N_DOMAIN` to your real self-hosted n8n domain.

## 3. Configure credentials (per workflow)

Each workflow has two nodes with `REPLACE_WITH_CREDENTIAL_ID` / `REPLACE_WITH_CLINIC_CALENDAR_ID` placeholders — open the node in the n8n canvas and set these manually (JSON import can't attach live credentials):

**Google Calendar nodes** (both workflows):
1. Click the node → **Credential** dropdown → **Create New Credential** → `Google Calendar OAuth2 API`.
2. Follow n8n's standard Google OAuth setup (Google Cloud project → enable Calendar API → OAuth consent screen → OAuth client ID → paste n8n's redirect URL → paste Client ID/Secret back into n8n → Connect).
3. In the **Calendar** field, switch to "By ID" (or use "From list") and select/enter your clinic calendar — e.g. a dedicated `Smile Dental Clinic Calendar` you create in Google Calendar. Use the **same calendar ID** in both workflows.

**Gmail node** (Book Appointment workflow only):
1. Click **Gmail - Send Confirmation Email** → Credential → Create New → `Gmail OAuth2 API`, same OAuth flow as above but for Gmail (scope `gmail.send` is enough).

## 4. Get your webhook URLs

After importing, open each workflow, click the Webhook trigger node, and copy the **Production URL** (only live once the workflow is Active). They'll look like:

```
https://YOUR_N8N_DOMAIN/webhook/check-availability
https://YOUR_N8N_DOMAIN/webhook/book-appointment
```

Toggle each workflow **Active** (top-right switch) once credentials are set.

## 5. Corrected Vapi tool JSON

Paste these into Vapi in place of your current tool definitions (only the `url` differs from what you already had):

**Tool 1 — CheckAvailability**: change `"url": "https://www.vapi.ai"` to:
```
"url": "https://YOUR_N8N_DOMAIN/webhook/check-availability"
```

**Tool 2 — BookAppointment**: use the `BookAppointment` config you already generated (from your n8n tool doc), with the same fix:
```
"url": "https://YOUR_N8N_DOMAIN/webhook/book-appointment"
```
Keep its `x-api-key: smile-dental-demo-secret` header — both workflows validate this header and reject requests (`401`) that don't match, so unauthorized parties can't hit your webhooks directly.

⚠️ **Before going live**, replace `smile-dental-demo-secret` with a strong, private secret in both the Vapi tool headers and the n8n IF nodes ("IF - Validate API Key" in each workflow) — the demo value is not secure for production.

## 6. How each workflow works

### Check Availability
`Webhook → Validate API key → Normalize input → Compute duration & day window (Luxon, America/Chicago) → Get busy events from Google Calendar for that day → Generate up to 5 open slots on a 30-min grid, skipping conflicts, filtered by morning/afternoon/evening if requested → Respond with { success, message, availableSlots[] }`

### Book Appointment
`Webhook → Validate API key → Normalize input → Check all required fields present → Build event title/description/start/end (Luxon) → Create Google Calendar event → On success: send Gmail confirmation → respond { success, message, appointmentId, appointmentDate, appointmentTime, provider }. On calendar failure: respond success:false with a 500 so the assistant can apologize and offer another time.`

## 7. Test before connecting Vapi

Use `curl` or Postman against each webhook first:

```bash
curl -X POST https://YOUR_N8N_DOMAIN/webhook/check-availability \
  -H "x-api-key: smile-dental-demo-secret" \
  -H "Content-Type: application/json" \
  -d '{"appointmentType":"Cleaning","preferredDate":"2026-07-10","preferredTime":"Morning","preferredProvider":"Dr. Emily Carter","patientType":"New","isEmergency":false}'
```

```bash
curl -X POST https://YOUR_N8N_DOMAIN/webhook/book-appointment \
  -H "x-api-key: smile-dental-demo-secret" \
  -H "Content-Type: application/json" \
  -d '{"firstName":"John","lastName":"Smith","phone":"5551234567","email":"johnsmith@email.com","dateOfBirth":"1995-02-14","patientType":"New","appointmentType":"Cleaning","appointmentDate":"2026-07-10","appointmentTime":"09:00 AM","provider":"Dr. Emily Carter","hasInsurance":true,"insuranceProvider":"Delta Dental","reasonForVisit":"Routine cleaning","additionalNotes":"Prefers morning appointments"}'
```

Check that the event actually appears in your Google Calendar and the confirmation email arrives before wiring Vapi to it.

## 8. Known verification note

Field names for the Google Calendar and Gmail nodes (e.g. `additionalFields.attendees`, `additionalFields.sendUpdates`, `emailType`) match n8n's current documented schema, but node parameter UIs occasionally shift between n8n versions. On first open in the canvas, if any field shows as unrecognized/red, just re-select its value from the dropdown that appears — the underlying logic and data flow won't need to change.

## 9. Scope note

Per your MVP plan, this build intentionally excludes: cancellation/reschedule flows, SMS reminders, insurance verification, payment collection, and multi-location routing. Those are natural next additions once this is validated.
