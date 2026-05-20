# Custom CRM Leads Sync (Zoho & Deluge)

A repository of production-ready, modular **Zoho Deluge Scripting** workflow templates for automation inside the Zoho Cloud ecosystem (Zoho Creator, Zoho CRM, and Zoho Flow).

## 🚀 Script Directory

1. **`leads_sync.dg` (Email Parser / CRM Integrator)**:
   - Configured as an inbound email parser.
   - Extracts keys like `Name`, `Email`, `Phone`, and `Requirements` from text-based notification emails.
   - Checks Zoho CRM via query searches to prevent duplicate lead profiles.
   - Creates new Leads records using `zoho.crm.createRecord`.

2. **`crm_followup.dg` (CRM Workflow Trigger)**:
   - Configured inside Zoho CRM workflow rules on Lead creation.
   - Automatically maps Lead owners and schedules a high-priority follow-up Task due in 24 hours.

3. **`form_validation.dg` (Creator Intake Validation)**:
   - Form-level script executing "On Submit" in Zoho Creator.
   - Validates input format patterns using regular expressions (Regex) for emails and numeric checks for phone numbers.
   - Halts submission (`cancel submit`) and alerts users in case of invalid inputs.

---

## ⚙️ How to Deploy inside Zoho
To use these scripts in your Zoho workspace:

### 1. Inbound Lead Email Parser:
- Set up a **Zoho Creator** application with a Form or use **Zoho Flow**.
- In the workflow editor, select **"On receipt of an email"** as the trigger.
- Copy-paste the content of `leads_sync.dg` into the Deluge script editor.
- Map the incoming parameters `emailSubject`, `emailBody`, and `senderEmail`.

### 2. CRM Follow-up Trigger:
- Log in to **Zoho CRM** -> **Setup** -> **Automation** -> **Workflow Rules**.
- Create a rule triggered on: **Record Action -> Create** for the **Leads** module.
- Add an action: **Function -> Write your own** and paste `crm_followup.dg`.

### 3. Creator Form Input Validation:
- Go to your **Zoho Creator Edit App** dashboard.
- Select your form and go to **Workflows -> Form Workflows**.
- Select **Created -> User Input** or **Validation on Submission**.
- Paste `form_validation.dg` and map the fields.
