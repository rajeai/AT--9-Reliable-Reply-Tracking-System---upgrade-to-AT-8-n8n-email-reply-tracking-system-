🔷 WORKFLOW NAME

Workflow 9.1 – Email Reply Tracking & CRM Update System

🧠 READ ME – DESCRIPTION

This workflow tracks incoming email replies from leads and updates the corresponding lead in Zoho CRM.

It extracts the lead identifier (LID) and Gmail thread ID from incoming emails, validates the data, and ensures accurate lead matching using email-based lookup.

Based on the result:
- If lead exists → Update lead (Reply Status = Replied, Lead Status = Contacted)
- If lead does not exist → Create new lead

This ensures automated reply tracking and prevents unnecessary follow-ups.

🧠 READ ME – CONTEXT (BUSINESS LOGIC)

Client Problem:
Leads reply via email, but CRM is not updated automatically. This causes:
- Missed replies
- Wrong follow-ups
- Poor lead tracking

Solution:
This workflow listens to Gmail replies, extracts identifiers, and updates CRM instantly.

Key Logic:
1. Capture reply from Gmail
2. Extract Email + LID + Thread ID
3. Validate identifiers
4. Check CRM (Zoho)
5. Update or create lead
6. Mark as Contacted (stop follow-ups)

⚙️ WORKFLOW ARCHITECTURE (SIMPLIFIED)

Gmail Trigger
   ↓
Extract Email + LID + Thread ID
   ↓
Validate Lead ID
   ↓
Check CRM (Email Search)
   ↓
IF Lead Exists → Update Lead
ELSE → Create Lead

🔧 NODE-BY-NODE CONFIG (CRITICAL PART)

✅ 1. Gmail Trigger

Node: Gmail Trigger
Mode: Every Minute

✅ 2. Extract Email

{{ $node["Gmail Trigger"].json.from.value[0].address }}

✅ 3. Extract Lead ID (VERY IMPORTANT)

{{
(
  ($node["Gmail Trigger"].json.subject || "").match(/LID-(\d+)/)?.[1]
  ||
  ($node["Gmail Trigger"].json.text || "").match(/LID-(\d+)/)?.[1]
  ||
  "NO_LEAD_ID"
)
}}
👉 Example:
	• Subject: Re: Offer [LID-123456] 
	• Output: 123456 

✅ 4. Extract Thread ID

{{ $node["Gmail Trigger"].json.threadId }}

✅ 5. Email Check (Zoho CRM API)

Method: GET
URL:
=https://www.zohoapis.in/crm/v2/Leads/search?criteria=(Email:equals:{{ $node["Edit Fields"].json.email }})

✅ 6. IF – Lead Exists

{{ $json.data[0] }}
Condition: exists

✅ 7. UPDATE LEAD (CORE LOGIC)

Lead ID:
{{ $json.data[0].id }}
Custom Fields:

Reply_Status = Replied
Last_Reply_Time = Current IST Time
Thread_ID = {{ $node["Edit Fields1"].json.thread_id }}
Lead Status:

Contacted

✅ 8. CREATE LEAD (Fallback)

Email = {{ extracted email }}
Thread_ID = {{ thread id }}
Reply_Status = New

🧪 TESTING DATA
Test Email:

Subject: Re: Your Offer [LID-132464300000588001]
Body: I'm interested, call me.

✅ EXPECTED OUTPUT
Case 1 (Lead Exists):

Lead Updated:
Reply_Status → Replied
Lead_Status → Contacted
Thread_ID → Stored
Case 2 (Lead Not Found):

New Lead Created

⚠️ COMMON ERRORS + FIXES
❌ Error 1: NO_LEAD_ID
👉 Cause: Missing LID in email
👉 Fix: Always include [LID-XXXX] in outgoing emails

❌ Error 2: data[0] undefined
👉 Cause: No lead found
👉 Fix: Add IF condition before update

❌ Error 3: Thread ID empty
👉 Cause: Non-reply email
👉 Fix: Add IF check before using thread_id

🔐 CREDENTIALS REQUIRED

1. Gmail OAuth2
   → Read emails permission

2. Zoho CRM OAuth2
   → Leads Read + Write access

3. (Optional) Twilio (if WhatsApp later)

🔐 SECURITY PRACTICES

- Never expose OAuth tokens
- Restrict Gmail access (read-only)
- Validate incoming email source
- Avoid updating CRM without validation

🚀 DEPLOYMENT

1. Activate workflow
2. Keep Gmail Trigger ON
3. Ensure polling is working
4. Monitor executions tab

📦 GITHUB DETAILS
Repo Name:

n8n-email-reply-tracking-system
Description:

Automated email reply tracking system using n8n, Gmail, and Zoho CRM with real-time lead status updates.
README Sections:

- Overview
- Workflow Diagram
- Setup Instructions
- Credentials Required
- Sample Data
- Known Issues

🎤 CLIENT DEMO SCRIPT (USE THIS)

“When a lead replies to your email, this system automatically detects it.

It extracts the lead ID from the email, finds the correct lead in your CRM, and marks them as ‘Contacted’.

This prevents unnecessary follow-ups and ensures your team responds quickly.”

✅ CLIENT SIGN-OFF CHECKLIST

✔ Email replies detected
✔ CRM updates correctly
✔ Lead status changes to Contacted
✔ No duplicate leads
✔ Follow-ups stopped after reply

📤 CLIENT HANDOVER FILES

1. n8n workflow JSON
2. Setup guide (PDF/Doc)
3. Credentials checklist
4. Demo video (optional but powerful)

🧠 FINAL REALITY CHECK
This workflow is:


