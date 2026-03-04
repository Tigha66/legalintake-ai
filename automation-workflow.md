# LegalIntake AI — Automation Workflow (Make.com)

## 📊 Architecture

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐    ┌─────────────┐
│  Lead       │───▶│   Make.com   │───▶│   OpenAI    │───▶│  Airtable   │
│  Source     │    │   Webhook    │    │  (Qualify)  │    │   (CRM)     │
│  (Chat/Form)│    └──────────────┘    └─────────────┘    └─────────────┘
└─────────────┘          │                                       │
                        ▼                                       ▼
                  ┌──────────────┐                          ┌─────────────┐
                  │  Case        │                          │  Google     │
                  │  Evaluation  │                          │  Calendar   │
                  └──────────────┘                          └─────────────┘
                        │                                         │
                        ▼                                         ▼
                  ┌──────────────┐                          ┌─────────────┐
                  │  Response    │                          │    Slack    │
                  │  Generator   │                          │   (Alert)   │
                  └──────────────┘                          └─────────────┘
```

---

## 🔌 Make.com Scenario 1: Case Intake

### Trigger: Webhook
```
URL: https://hook.make.com/your-legal-webhook-id
Methods: POST
Data: { name, phone, email, incident_type, incident_date, injuries, location }
```

### Module 1: OpenAI - Case Qualification
```
Model: gpt-4
Prompt:
Evaluate this personal injury case potential.

Incident: {{1.incident_type}}
Injury type: {{1.injuries}}
When: {{1.incident_date}}
Where: {{1.location}}

Score 1-10 on:
- case_value_potential: (1-10)
- liability_clarity: (1-10)
- damages_potential: (1-10)
- urgency: (1-10)

Return JSON:
{
  "score": <average>,
  "category": "high/medium/low",
  "qualifies": true/false,
  "reason": "brief explanation"
}
```

### Module 2: Router - By Score
- **If score >= 7 (High)** → Priority path
- **If score 4-6 (Medium)** → Standard path
- **If score < 4 (Low)** → Nurture path

### Module 3: Airtable - Create Case Record
```
Table: Cases
Fields:
- Name: {{1.name}}
- Phone: {{1.phone}}
- Email: {{1.email}}
- Incident Type: {{1.incident_type}}
- Incident Date: {{1.incident_date}}
- Injuries: {{1.injuries}}
- Location: {{1.location}}
- Case Score: {{2.score}}
- Category: {{2.category}}
- Status: New
- Priority: {{2.category}}
- Source: {{1.source}}
- Created: {{NOW}}
```

### Module 4: OpenAI - Generate Initial Response
```
Model: gpt-4
Prompt:
You are a professional legal intake specialist. Generate a response.

Client: {{1.name}}
Incident: {{1.incident_type}}

Tone: Professional, empathetic, but direct
Include: Acknowledgment, next question, reassurance
Max: 3 sentences
```

### Module 5: Router (by Channel)
- **Website Chat** → HTTP Response
- **SMS** → Twilio Send SMS
- **Facebook** → HTTP to Facebook API

---

## 🔌 Make.com Scenario 2: Case Qualification Questions

### Trigger: Airtable - Watch Records
```
Table: Cases
Condition: Status = "New" AND Initial_Response_Sent = true
```

### Module 1: OpenAI - Generate Qualification Questions
```
Model: gpt-4
Prompt:
Generate the next qualification question for a PI case.

Incident Type: {{1.incident_type}}
Current Step: {{1.intake_step || 1}}

Return JSON:
{
  "question": "question text",
  "field_name": "db_field_name",
  "options": ["option1", "option2"] (if multiple choice)
}
```

### Module 2: Router
- **If needs more info** → Send question to client
- **If complete** → Proceed to attorney scheduling

### Module 3: OpenAI - Generate Case Summary (when complete)
```
Model: gpt-4
Prompt:
Generate a case summary for the attorney.

Client: {{1.name}}
Incident: {{1.incident_type}}
Date: {{1.incident_date}}
Injuries: {{1.injuries}}
Location: {{1.location}}
Medical: {{1.medical_treatment}}
Employment: {{1.employment_impact}}

Format:
## Case Summary

**Client:** {{name}}
**Incident:** {{type}} on {{date}}
**Injuries:** {{injuries}}
**Medical Treatment:** {{medical}}
**Employment Impact:** {{employment}}
**Liability Assessment:** {{liability}}
**Recommended Action:** {{action}}
```

### Module 4: Airtable - Update Case
```
Record: {{1.record_id}}
Fields:
- Status: Qualified
- Case Summary: {{3.summary}}
- Intake Complete: true
- Ready for Review: true
```

---

## 🔌 Make.com Scenario 3: High-Value Case Alert

### Trigger: Airtable - Watch Records
```
Table: Cases
Condition: Priority = "high" AND Attorney_Notified = false
```

### Module 1: Slack - Urgent Alert
```
Channel: #case-alerts
Message:
🚨 HIGH VALUE CASE ALERT

Client: {{1.name}}
Phone: {{1.phone}}
Incident: {{1.incident_type}}
Score: {{1.case_score}}/10
Category: {{1.category}}

View in Airtable: {{airtable_record_url}}
```

### Module 2: Email - Notify Attorney
```
To: attorney@lawfirm.com
Subject: 🚨 Urgent: New High-Value Case - {{1.name}}
Body:
New case requires immediate attention.

Client: {{1.name}}
Phone: {{1.phone}}
Incident: {{1.incident_type}}
Case Score: {{1.case_score}}

Case Summary:
{{case_summary}}

Action Required: Schedule consultation
```

### Module 3: Airtable - Update
```
Record: {{1.record_id}}
Fields:
- Attorney_Notified: true
- Notification_Sent: {{NOW}}
- Notification_Method: "slack+email"
```

---

## 🔌 Make.com Scenario 4: Consultation Scheduling

### Trigger: Case marked "Ready for Review"

### Module 1: Google Calendar - Check Availability
```
Calendar: attorney@lawfirm.com
Time Frame: Next 7 days
Working Hours: 9am-5pm
```

### Module 2: OpenAI - Generate Scheduling Message
```
Model: gpt-4
Prompt:
Generate a scheduling message for a legal consultation.

Available times from {{1.calendar}}

Format:
"Thank you for providing that information. Our attorney would like to speak with you. Here are available times this week:

📅 [Date 1] at [Time 1]
📅 [Date 2] at [Time 2]
📅 [Date 3] at [Time 3]

Which works best for you?"
```

### Module 3: Router - by Channel
- **SMS** → Twilio Send SMS
- **Email** → Gmail Send Email

### Module 4: Google Calendar - Create Event (when confirmed)
```
Title: Case Consultation - {{1.name}}
Start: {{selected_time}}
Duration: 30 minutes
Attendees: {{1.email}}, attorney@lawfirm.com
Description: {{1.case_summary}}
```

### Module 5: Airtable - Update Case
```
Record: {{1.record_id}}
Fields:
- Status: Scheduled
- Consultation Date: {{4.start_time}}
- Consultation Link: {{4.meeting_link}}
```

---

## 🔌 Make.com Scenario 5: Follow-Up Sequence

### Trigger: Scheduled - Every 2 days

### Module 1: Airtable - Get Pending Cases
```
Table: Cases
Condition: Status IN ["New", "Qualified"] AND Days_Since_Last_Contact > 3
```

### Module 2: OpenAI - Generate Follow-Up
```
Model: gpt-4
Prompt:
Generate a follow-up message for a legal case lead who hasn't responded.

Case: {{1.incident_type}}
Last Contact: {{1.last_contact_date}}
Tone: Professional, empathetic, not pushy

Max: 2 sentences
Include: Available to answer questions
```

### Module 3: Router
- **If priority = high** → Immediate send + Urgent alert
- **If priority = medium/low** → Add to email sequence

### Module 4: Twilio - Send SMS
```
To: {{1.phone}}
Body: {{2.message}}
```

### Module 5: Airtable - Update
```
Record: {{1.record_id}}
Fields:
- Last Contact: {{NOW}}
- Follow-Up Count: +1
```

---

## 📋 Airtable Base Structure

### Table: Cases
| Field | Type | Description |
|-------|------|-------------|
| Name | Single line text | Client name |
| Phone | Phone number | Contact |
| Email | Email | Contact |
| Incident Type | Single select | car, truck, workplace, slip_fall, medical, other |
| Incident Date | Date | When it happened |
| Injuries | Long text | Description of injuries |
| Location | Single line text | Where incident occurred |
| Medical Treatment | Long text | Any treatment received |
| Employment Impact | Long text | Work status since incident |
| Case Score | Number | 1-10 |
| Category | Single select | high, medium, low |
| Status | Single select | New, Qualified, Scheduled, Closed |
| Priority | Single select | high, medium, low |
| Case Summary | Long text | AI-generated summary |
| Source | Single select | website, google_ads, facebook, referral |
| Created | Created time | Record created |
| Last Contact | Date | Last follow-up |
| Follow-Up Count | Number | Number of attempts |
| Attorney Notified | Checkbox | Alert sent? |
| Consultation Date | Date | Scheduled meeting |

### Table: Consultations
| Field | Type | Description |
|-------|------|-------------|
| Case | Link to Cases | Related case |
| Date | Date | Appointment |
| Time | Single line text | Time slot |
| Attorney | Single line text | Who |
| Status | Single select | Scheduled, Completed, No-Show, Cancelled |
| Notes | Long text | Call notes |

---

## 🔧 Setup Instructions

### Step 1: Create Airtable Base
1. Import structure above
2. Get API key and Base ID
3. Share with Make.com

### Step 2: Set Up Make.com Scenarios
1. Create 5 scenarios (copy modules)
2. Get webhook URL
3. Test with sample data

### Step 3: Configure OpenAI
1. Add API key
2. Set temperature: 0.3 (consistent)
3. Use gpt-4 for best results

### Step 4: Connect Google Calendar
1. Connect Google account
2. Select attorney calendar
3. Set working hours

### Step 5: Set Up Slack Alerts
1. Create #case-alerts channel
2. Add incoming webhook
3. Test notifications

---

## 💰 Cost Estimate

| Component | Monthly Cost |
|-----------|-------------|
| Make.com Pro | $9 |
| OpenAI (500 cases) | ~$50 |
| Airtable Pro | $20 |
| Twilio (SMS) | ~$20 |
| Google Workspace | $12 |
| **Total** | **~$111/mo** |

With 10 clients at $1,997/mo = $19,970/mo revenue
**Net profit: ~$19,800/mo**

One $30k case = 27 months of operations covered
