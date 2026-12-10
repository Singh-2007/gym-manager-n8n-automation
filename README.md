# Gym Manager Automation (n8n + Google Sheets + WhatsApp + Razorpay)

A production-ready, end-to-end membership management and payment automation system built with **n8n**, **Google Sheets**, **WhatsApp Business Cloud API**, and **Razorpay** (with a manual Cash/UPI fallback). Designed to replace manual registers for small-to-medium gyms (100–150+ members) with automated onboarding, expiry reminders, idempotent payment tracking, and daily owner reporting.

## Architecture Overview

| Workflow | Trigger | Purpose |
| :--- | :--- | :--- |
| `1 - New Member Entry` | n8n Form Trigger | Normalizes phone numbers (`91XXXXXXXXXX`), generates `GYM-` IDs, computes month-end-safe expiry dates, upserts to Google Sheets, and sends an opt-in welcome template. |
| `2 - Expiry Reminder` | Schedule (`09:00 IST`) | Filters opted-in members expiring in `3` days or `0` days (today), sends Meta-approved Utility templates with `continueOnFail`, and logs `last_reminder_date`. |
| `3 - Payment Update` | Razorpay Webhook / Form | Verifies Razorpay `HMAC-SHA256` signatures on raw request bodies (`payment_link.paid`), enforces idempotency via `last_payment_ref`, and extends `expiry_date` (or handles manual Cash/UPI payments). |
| `4 - Daily Report` | Schedule (`08:00 IST`) | Aggregates Active, Expired, and Pending member counts with member name lists and emails/messages the owner. |
| `5 - Global Error Notifier` | n8n Error Trigger | Catches execution failures across Workflows 1–4 and sends immediate diagnostic alerts via Gmail. |

## Key Engineering Highlights

- **Timezone & Date Safety:** All schedules and JavaScript date calculations are pinned to `Asia/Kolkata` and formatted strictly as plain-text `YYYY-MM-DD` (`en-CA` locale) to prevent Google Sheets locale mismatches.
- **Month-End Clamping:** Membership duration math (`addMonths`) clamps end-of-month dates accurately (e.g., `2026-01-31` + 1 month = `2026-02-28`).
- **Webhook Security & Idempotency:** Razorpay webhooks use raw-body `HMAC-SHA256` signature verification (`x-razorpay-signature`) and check `last_payment_ref` so duplicate webhook retries never double-extend a membership.
- **WhatsApp Compliance:** Enforces explicit member opt-in and uses strictly non-promotional **Utility** templates (`gym_welcome_utility`, `gym_expiry_reminder_utility`, `gym_daily_owner_report_utility`).
- **Fault Isolation:** Reminder batches use `continueOnFail` and only update `last_reminder_date` when the WhatsApp API call succeeds.

## Repository Structure

```text
gym-manager-n8n-automation/
├── README.md
├── .gitignore
└── workflows/
    ├── 1_new_member_entry.json
    ├── 2_expiry_reminder.json
    ├── 3_payment_update.json
    ├── 4_daily_report.json
    └── 5_global_error_notifier.json
```

## Google Sheets Database Schema

### Tab 1: `Members`
Exact Row 1 headers (format date columns `G`, `H`, `J`, `K` as **Plain text**):

`member_id` | `name` | `phone` | `plan` | `plan_months` | `fee` | `start_date` | `expiry_date` | `payment_status` | `last_payment_date` | `last_reminder_date` | `last_payment_ref`

*(Optional Column `M`: `whatsapp_opt_in`)*

### Tab 2: `Dashboard` (Formula-Only)

| Metric | Formula |
| :--- | :--- |
| Total Members | `=COUNTA(Members!A2:A)` |
| Active Members | `=SUMPRODUCT((Members!H2:H<>"")*(Members!H2:H>=TEXT(TODAY(),"yyyy-mm-dd")))` |
| Expired Members | `=SUMPRODUCT((Members!H2:H<>"")*(Members!H2:H<TEXT(TODAY(),"yyyy-mm-dd")))` |
| Pending Payments | `=COUNTIF(Members!I2:I,"Pending")` |

## Quick Setup

1. **Create the Google Sheet:** Set up `Members` and `Dashboard` tabs using the schema above.
2. **Import Workflows:** In n8n, import all five JSON files from `workflows/` (start with `5_global_error_notifier.json`).
3. **Configure Credentials:** Connect **Google Sheets OAuth2**, **WhatsApp Business Cloud**, and **Gmail OAuth2** in n8n.
4. **Replace Placeholders:** Update `REPLACE_WITH_GOOGLE_SHEET_ID`, `REPLACE_WITH_WHATSAPP_PHONE_NUMBER_ID`, `REPLACE_WITH_RAZORPAY_WEBHOOK_SECRET`, and `owner@example.com`.
5. **Link Error Workflow & Activate:** Publish `Global Error Notifier`, select it under **Settings → Error Workflow** in Workflows 1–4, verify `Asia/Kolkata` timezone, test with dummy data, and activate all workflows.
