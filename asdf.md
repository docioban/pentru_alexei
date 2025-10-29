🏗️ High-Level Architecture Overview
┌─────────────────────────────────────────────────────────────────┐
│                         USER LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────┐        ┌──────────────────┐              │
│  │ Chrome Extension │        │  Web Dashboard   │              │
│  │  (Calendar UI)   │        │ (app.calendai.com)│             │
│  └────────┬─────────┘        └────────┬─────────┘              │
│           │                           │                         │
│           └───────────┬───────────────┘                         │
│                       │                                         │
│                       │ HTTPS/WSS                               │
│                       ▼                                         │
└─────────────────────────────────────────────────────────────────┘
                        │
┌───────────────────────┼─────────────────────────────────────────┐
│                       │      APPLICATION LAYER                   │
├───────────────────────┼─────────────────────────────────────────┤
│                       ▼                                          │
│              ┌─────────────────┐                                │
│              │  Load Balancer  │                                │
│              │  (Caddy/Nginx)  │                                │
│              └────────┬────────┘                                │
│                       │                                          │
│         ┌─────────────┼─────────────┐                           │
│         ▼             ▼             ▼                           │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐                    │
│   │ FastAPI  │  │ FastAPI  │  │ FastAPI  │                    │
│   │ Instance │  │ Instance │  │ Instance │                    │
│   │    #1    │  │    #2    │  │    #3    │                    │
│   └────┬─────┘  └────┬─────┘  └────┬─────┘                    │
│        │             │             │                            │
│        └─────────────┼─────────────┘                           │
│                      │                                          │
│         ┌────────────┼────────────┐                            │
│         ▼            ▼            ▼                            │
│   ┌──────────────────────────────────┐                         │
│   │    WebSocket Server (Socket.IO)  │                         │
│   │    (Real-time status updates)    │                         │
│   └──────────────────────────────────┘                         │
└─────────────────────────────────────────────────────────────────┘
                        │
┌───────────────────────┼─────────────────────────────────────────┐
│                       │      ORCHESTRATION LAYER                 │
├───────────────────────┼─────────────────────────────────────────┤
│                       ▼                                          │
│              ┌─────────────────┐                                │
│              │  Temporal Server│                                │
│              │  (Workflow Engine)                               │
│              └────────┬────────┘                                │
│                       │                                          │
│         ┌─────────────┼─────────────┐                           │
│         ▼             ▼             ▼                           │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐                    │
│   │ Worker 1 │  │ Worker 2 │  │ Worker 3 │                    │
│   │(Meetings)│  │(Confirm) │  │(Callback)│                    │
│   └──────────┘  └──────────┘  └──────────┘                    │
└─────────────────────────────────────────────────────────────────┘
                        │
┌───────────────────────┼─────────────────────────────────────────┐
│                       │      DATA LAYER                          │
├───────────────────────┼─────────────────────────────────────────┤
│         ┌─────────────┼─────────────────┐                       │
│         ▼             ▼                 ▼                       │
│   ┌──────────┐  ┌──────────┐    ┌──────────┐                  │
│   │PostgreSQL│  │  Redis   │    │  S3/Blob │                  │
│   │(Primary) │  │ (Cache)  │    │ Storage  │                  │
│   │          │  │ (Queue)  │    │(Recordings)                 │
│   └──────────┘  └──────────┘    └──────────┘                  │
└─────────────────────────────────────────────────────────────────┘
                        │
┌───────────────────────┼─────────────────────────────────────────┐
│                       │   EXTERNAL SERVICES LAYER                │
├───────────────────────┼─────────────────────────────────────────┤
│         ┌─────────────┼─────────────────┐                       │
│         ▼             ▼                 ▼                       │
│   ┌──────────┐  ┌──────────┐    ┌──────────┐                  │
│   │ Google   │  │ Vapi.ai  │    │Apollo.io │                  │
│   │Calendar  │  │ (Voice)  │    │(Enrich)  │                  │
│   │   API    │  └──────────┘    └──────────┘                  │
│   └──────────┘                                                  │
│         │                                                       │
│         ▼                                                       │
│   ┌──────────┐  ┌──────────┐    ┌──────────┐                  │
│   │ HubSpot  │  │ OpenAI   │    │  Stripe  │                  │
│   │   CRM    │  │   API    │    │ Payment  │                  │
│   └──────────┘  └──────────┘    └──────────┘                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Data Flow Diagrams

### **Flow 1: User Schedules Meeting Confirmation**
```
┌──────────────────────────────────────────────────────────────┐
│  STEP 1: User Action                                         │
└──────────────────────────────────────────────────────────────┘

User (Chrome Extension)
  │
  │ Click [🤖 Confirm with AI] button
  │
  ▼
Chrome Extension (Content Script)
  │
  │ Extract meeting data:
  │ ├─ Meeting ID
  │ ├─ Title, Time, Location
  │ └─ Attendee emails
  │
  │ POST /api/meetings/schedule-confirmation
  │ Authorization: Bearer {jwt_token}
  │
  ▼
FastAPI Backend
  │
  │ 1. Validate JWT token
  │ 2. Verify meeting ownership
  │ 3. Check attendee list
  │
  ▼
Decision: Need phone numbers?
  │
  │ YES
  │
  ▼
Apollo.io API
  │
  │ For each attendee email:
  │ POST /api/v1/people/match
  │ Body: { "email": "john@acme.com" }
  │
  ▼
Apollo Response
  │
  │ Returns:
  │ {
  │   "phone": "+1-555-123-4567",
  │   "name": "John Smith",
  │   "title": "VP Sales"
  │ }
  │
  ▼
PostgreSQL
  │
  │ INSERT INTO meetings (...)
  │ INSERT INTO attendees (...)
  │ UPDATE attendees SET phone = ...
  │
  ▼
Temporal Workflow
  │
  │ Start workflow:
  │ MeetingConfirmationWorkflow.execute({
  │   meeting_id,
  │   scheduled_time: meeting_time - 24h
  │ })
  │
  ▼
Response to User
  │
  │ 200 OK
  │ {
  │   "status": "scheduled",
  │   "confirmation_time": "2025-11-01T14:00:00Z"
  │ }
  │
  ▼
Chrome Extension
  │
  │ Update UI:
  │ Badge: ⏳ Pending → 📞 Scheduled
  │
  └─ User sees confirmation scheduled
```

---

### **Flow 2: AI Makes Confirmation Call (24h Before Meeting)**
```
┌──────────────────────────────────────────────────────────────┐
│  STEP 2: Automated Confirmation (Temporal Workflow)          │
└──────────────────────────────────────────────────────────────┘

Temporal Scheduler
  │
  │ Triggers at: meeting_time - 24h
  │
  ▼
Temporal Worker (Confirmation)
  │
  │ 1. Fetch meeting from PostgreSQL
  │ 2. Get attendees with phone numbers
  │
  ▼
For Each Attendee:
  │
  │ Attendee: John Smith
  │ Phone: +1-555-123-4567
  │
  ▼
Vapi.ai API
  │
  │ POST /call/create
  │ {
  │   "phone_number": "+15551234567",
  │   "assistant_id": "{user_assistant_id}",
  │   "metadata": {
  │     "meeting_id": "...",
  │     "attendee_id": "..."
  │   }
  │ }
  │
  ▼
Vapi.ai (Voice AI System)
  │
  │ 1. Allocates outbound number (via Twilio)
  │ 2. Initiates phone call
  │ 3. Connects to prospect
  │
  ▼
Phone Call Conversation
  │
  │ AI: "Hi John, this is Sarah's assistant calling
  │      to confirm your product demo tomorrow at 2pm.
  │      Will you be available?"
  │
  │ Prospect: "Yes, I'll be there"
  │
  │ AI: "Great! I've marked you as confirmed.
  │      Looking forward to seeing you tomorrow!"
  │
  ▼
Vapi.ai Processing
  │
  │ 1. Speech-to-Text (Deepgram)
  │ 2. Records conversation
  │ 3. Stores transcript
  │
  │ Webhook callback to:
  │ POST /api/webhooks/vapi/call-ended
  │
  ▼
FastAPI Webhook Handler
  │
  │ Receives:
  │ {
  │   "call_id": "...",
  │   "status": "completed",
  │   "duration": 47,
  │   "transcript": "...",
  │   "recording_url": "..."
  │ }
  │
  ▼
OpenAI API (Parse Response)
  │
  │ POST /v1/chat/completions
  │ {
  │   "model": "gpt-4o",
  │   "messages": [{
  │     "role": "system",
  │     "content": "Parse this transcript and extract:
  │                 - confirmation_status (confirmed/declined/reschedule)
  │                 - new_time (if rescheduled)
  │                 - notes"
  │   }, {
  │     "role": "user",
  │     "content": "{transcript}"
  │   }]
  │ }
  │
  ▼
OpenAI Response
  │
  │ {
  │   "confirmation_status": "confirmed",
  │   "confidence": 0.95,
  │   "notes": "Attendee enthusiastic, no concerns"
  │ }
  │
  ▼
PostgreSQL Update
  │
  │ UPDATE attendees
  │ SET status = 'confirmed',
  │     call_transcript = ...,
  │     call_duration = 47,
  │     updated_at = NOW()
  │ WHERE id = attendee_id
  │
  │ INSERT INTO call_logs (...)
  │
  ▼
Decision: All attendees confirmed?
  │
  │ YES
  │
  ▼
Google Calendar API
  │
  │ PATCH /calendar/v3/events/{event_id}
  │ {
  │   "extendedProperties": {
  │     "private": {
  │       "calendai_status": "confirmed",
  │       "calendai_confirmed_at": "2025-10-31T14:23:00Z"
  │     }
  │   },
  │   "colorId": "10"  // Green
  │ }
  │
  ▼
HubSpot CRM Update
  │
  │ POST /crm/v3/objects/meetings/{meeting_id}
  │ {
  │   "properties": {
  │     "hs_meeting_outcome": "SCHEDULED",
  │     "calendai_confirmation_status": "confirmed",
  │     "calendai_last_contact": "2025-10-31T14:23:00Z"
  │   }
  │ }
  │
  │ Create activity:
  │ POST /crm/v3/objects/calls
  │ {
  │   "properties": {
  │     "hs_call_body": "{transcript}",
  │     "hs_call_duration": 47000,
  │     "hs_call_status": "COMPLETED"
  │   }
  │ }
  │
  ▼
WebSocket Broadcast
  │
  │ Emit to user's connection:
  │ {
  │   "type": "meeting_status_update",
  │   "meeting_id": "...",
  │   "status": "confirmed",
  │   "attendee": "John Smith"
  │ }
  │
  ▼
Chrome Extension (Real-time Update)
  │
  │ Receives WebSocket message
  │ Updates badge: 📱 Calling → ✅ Confirmed
  │ Shows notification: "John confirmed!"
  │
  ▼
Email Notification (Resend API)
  │
  │ POST /emails
  │ {
  │   "to": "user@company.com",
  │   "subject": "Meeting Confirmed: Product Demo",
  │   "html": "John Smith confirmed attendance..."
  │ }
  │
  └─ User receives email confirmation
```

---

### **Flow 3: Reschedule Scenario**
```
┌──────────────────────────────────────────────────────────────┐
│  STEP 3: Prospect Requests Reschedule                        │
└──────────────────────────────────────────────────────────────┘

Vapi.ai Call
  │
  │ AI: "Will you be available at 2pm tomorrow?"
  │ Prospect: "Actually, can we do 3pm instead?"
  │
  ▼
OpenAI Parse
  │
  │ Extracts:
  │ {
  │   "status": "reschedule_requested",
  │   "new_time": "15:00",
  │   "reason": "schedule conflict"
  │ }
  │
  ▼
Google Calendar API (Check Availability)
  │
  │ GET /calendar/v3/freebusy
  │ {
  │   "timeMin": "2025-11-01T15:00:00Z",
  │   "timeMax": "2025-11-01T16:00:00Z",
  │   "items": [{"id": "primary"}]
  │ }
  │
  ▼
Response: Available ✅
  │
  ▼
Vapi.ai (Continue Call)
  │
  │ AI: "Let me check... Yes, 3pm works!
  │      I've updated your meeting to 3pm.
  │      See you then!"
  │
  ▼
Google Calendar API (Update Event)
  │
  │ PATCH /calendar/v3/events/{event_id}
  │ {
  │   "start": {
  │     "dateTime": "2025-11-01T15:00:00Z"
  │   },
  │   "end": {
  │     "dateTime": "2025-11-01T16:00:00Z"
  │   }
  │ }
  │
  ▼
PostgreSQL Update
  │
  │ UPDATE meetings
  │ SET start_time = '2025-11-01 15:00:00',
  │     status = 'rescheduled',
  │     original_time = '2025-11-01 14:00:00'
  │
  ▼
HubSpot CRM
  │
  │ Update meeting time
  │ Add note: "Rescheduled by prospect request"
  │
  ▼
WebSocket → Chrome Extension
  │
  │ Badge: 📅 Rescheduled (orange)
  │
  ▼
Email Notification
  │
  │ "Your meeting has been rescheduled to 3pm"
  │
  └─ Process complete

🗄️ Database Schema
sql-- Users
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255),
    google_id VARCHAR(255) UNIQUE,
    voice_id VARCHAR(255),  -- ElevenLabs voice ID
    subscription_tier VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Meetings
CREATE TABLE meetings (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    google_event_id VARCHAR(255),
    title VARCHAR(500),
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    location VARCHAR(500),
    status VARCHAR(50),  -- pending, scheduled, confirmed, failed
    confirmation_scheduled_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Attendees
CREATE TABLE attendees (
    id UUID PRIMARY KEY,
    meeting_id UUID REFERENCES meetings(id),
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(50),
    name VARCHAR(255),
    title VARCHAR(255),
    company VARCHAR(255),
    status VARCHAR(50),  -- pending, confirmed, declined, no_answer
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Call Logs
CREATE TABLE call_logs (
    id UUID PRIMARY KEY,
    attendee_id UUID REFERENCES attendees(id),
    meeting_id UUID REFERENCES meetings(id),
    vapi_call_id VARCHAR(255),
    phone_number VARCHAR(50),
    duration_seconds INTEGER,
    status VARCHAR(50),  -- completed, failed, no_answer, busy
    transcript TEXT,
    recording_url VARCHAR(500),
    cost_cents INTEGER,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Workflow State (Temporal)
CREATE TABLE workflow_executions (
    id UUID PRIMARY KEY,
    workflow_id VARCHAR(255) UNIQUE,
    workflow_type VARCHAR(100),
    meeting_id UUID REFERENCES meetings(id),
    status VARCHAR(50),  -- running, completed, failed
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    error_message TEXT
);
```

---

## 🔐 Security Architecture
```
┌──────────────────────────────────────────────────────────────┐
│  SECURITY LAYERS                                              │
└──────────────────────────────────────────────────────────────┘

1. Transport Security
   ├─ HTTPS/TLS 1.3 (all communications)
   ├─ SSL Certificates (Let's Encrypt)
   └─ WebSocket Secure (WSS)

2. Authentication
   ├─ OAuth 2.0 (Google)
   ├─ JWT tokens (access + refresh)
   ├─ Token rotation (7-day expiry)
   └─ Secure token storage (httpOnly cookies)

3. API Security
   ├─ Rate limiting (100 req/min per user)
   ├─ CORS configuration (whitelist)
   ├─ Request validation (Pydantic)
   └─ SQL injection prevention (parameterized queries)

4. Data Security
   ├─ Encryption at rest (PostgreSQL)
   ├─ Encrypted backups
   ├─ PII data handling (GDPR compliant)
   └─ Secure credential storage (environment variables)

5. Infrastructure Security
   ├─ Firewall rules (UFW)
   ├─ Fail2ban (brute force protection)
   ├─ SSH key-only access
   ├─ Regular security updates
   └─ DDoS protection (Cloudflare)

6. Monitoring & Logging
   ├─ Sentry (error tracking)
   ├─ Access logs (Caddy)
   ├─ Audit trail (database)
   └─ Anomaly detection
```

---

## 📡 API Communication Patterns

### **REST API Endpoints**
```
Authentication:
POST   /api/auth/google/callback       # OAuth callback
POST   /api/auth/refresh               # Refresh JWT
POST   /api/auth/logout                # Invalidate token

Meetings:
GET    /api/meetings                   # List all meetings
GET    /api/meetings/{id}              # Get meeting details
POST   /api/meetings/schedule-confirmation
PATCH  /api/meetings/{id}/status       # Update status

Calendar:
POST   /api/calendar/connect           # Connect Google Calendar
GET    /api/calendar/sync              # Trigger sync
DELETE /api/calendar/disconnect        # Remove connection

Attendees:
GET    /api/attendees/{meeting_id}     # List attendees
POST   /api/attendees/enrich           # Enrich contact data

Calls:
GET    /api/calls/{meeting_id}         # Get call history
GET    /api/calls/{id}/transcript      # Get transcript
GET    /api/calls/{id}/recording       # Get recording URL

Voice:
POST   /api/voice/upload               # Upload voice sample
POST   /api/voice/clone                # Create voice clone
GET    /api/voice/samples              # List voice samples

Webhooks:
POST   /api/webhooks/vapi/call-ended   # Vapi callback
POST   /api/webhooks/google/calendar   # Calendar updates
POST   /api/webhooks/stripe/payment    # Payment events

Settings:
GET    /api/settings                   # Get user settings
PATCH  /api/settings                   # Update settings
POST   /api/settings/integrations      # Add integration

Billing:
GET    /api/billing/subscription       # Current subscription
POST   /api/billing/checkout           # Create checkout session
POST   /api/billing/portal             # Billing portal link
```

### **WebSocket Events**
```
Client → Server:
{
  "type": "subscribe",
  "channel": "user_meetings",
  "user_id": "..."
}

Server → Client:
{
  "type": "meeting_status_update",
  "meeting_id": "...",
  "status": "confirmed",
  "attendee_name": "John Smith",
  "timestamp": "2025-10-31T14:23:00Z"
}

{
  "type": "call_started",
  "meeting_id": "...",
  "attendee_id": "...",
  "phone": "+1-555-123-4567"
}

{
  "type": "call_completed",
  "meeting_id": "...",
  "outcome": "confirmed",
  "transcript": "..."
}
```

---

## 🔄 Workflow Engine (Temporal)
```
┌──────────────────────────────────────────────────────────────┐
│  TEMPORAL WORKFLOWS                                           │
└──────────────────────────────────────────────────────────────┘

Workflow: MeetingConfirmationWorkflow
├─ Trigger: 24 hours before meeting
├─ Activities:
│  ├─ 1. EnrichContactsActivity
│  │    └─ Apollo.ai: Get phone numbers
│  │
│  ├─ 2. ScheduleCallsActivity
│  │    └─ For each attendee:
│  │       ├─ MakeVoiceCallActivity
│  │       ├─ Wait for callback (max 5 min)
│  │       └─ ParseResponseActivity (OpenAI)
│  │
│  ├─ 3. UpdateCalendarActivity
│  │    └─ Google Calendar: Update event
│  │
│  ├─ 4. UpdateCRMActivity
│  │    └─ HubSpot: Add notes & status
│  │
│  └─ 5. NotifyUserActivity
│       └─ Send email confirmation
│
└─ Retry Policy:
   ├─ Max attempts: 3
   ├─ Backoff: Exponential (2h, 4h, 8h)
   └─ Timeout: 24 hours

Workflow: RescheduleWorkflow
├─ Trigger: Prospect requests reschedule
├─ Activities:
│  ├─ 1. CheckAvailabilityActivity
│  │    └─ Google Calendar: Check free/busy
│  │
│  ├─ 2. UpdateEventActivity
│  │    └─ Google Calendar: Move event
│  │
│  ├─ 3. NotifyAttendeesActivity
│  │    └─ Email all attendees
│  │
│  └─ 4. UpdateCRMActivity
│       └─ HubSpot: Log reschedule
│
└─ Rollback on failure: Revert calendar changes
```

---

## 📊 Monitoring & Observability
```
┌──────────────────────────────────────────────────────────────┐
│  MONITORING STACK                                             │
└──────────────────────────────────────────────────────────────┘

Application Monitoring:
├─ Sentry (Error tracking & performance)
│  ├─ Error rates
│  ├─ Performance metrics
│  └─ User feedback

Infrastructure Monitoring:
├─ Hetzner Cloud Console
│  ├─ CPU/Memory usage
│  ├─ Disk I/O
│  └─ Network traffic

Uptime Monitoring:
├─ UptimeRobot (External checks)
│  ├─ API health check every 5 min
│  ├─ Dashboard availability
│  └─ WebSocket connectivity

Logs:
├─ Caddy access logs
├─ Application logs (structured JSON)
├─ PostgreSQL slow query log
└─ Temporal workflow logs

Alerts:
├─ Email: Critical errors
├─ Slack: Service degradation
└─ SMS: Complete outage

Metrics Tracked:
├─ API response time (p50, p95, p99)
├─ Call success rate
├─ Workflow completion rate
├─ Database query performance
└─ WebSocket connection count
```

---

## 🚀 Deployment Architecture
```
┌──────────────────────────────────────────────────────────────┐
│  DEPLOYMENT PIPELINE (GitHub Actions)                         │
└──────────────────────────────────────────────────────────────┘

1. Developer pushes to main branch
   │
   ▼
2. GitHub Actions triggered
   │
   ├─ Run tests (pytest)
   ├─ Lint code (ruff, black)
   ├─ Build Docker images
   └─ Security scan (Trivy)
   │
   ▼
3. Push images to registry
   │
   ├─ Docker Hub
   └─ Tag: latest, {commit_sha}
   │
   ▼
4. SSH to production server
   │
   ├─ Pull new images
   ├─ Run database migrations
   ├─ Rolling update (zero downtime)
   │  ├─ Stop container 1
   │  ├─ Start new container 1
   │  ├─ Health check
   │  ├─ Stop container 2
   │  └─ Start new container 2
   │
   ▼
5. Smoke tests
   │
   ├─ Health endpoint
   ├─ Database connectivity
   └─ External API connectivity
   │
   ▼
6. Notify team
   │
   └─ Slack: "Deployment successful ✅"

Rollback procedure:
├─ Keep last 3 Docker images
├─ One-command rollback: ./scripts/rollback.sh
└─ Automatic rollback on health check failure
```

---

## 💾 Backup & Disaster Recovery
```
┌──────────────────────────────────────────────────────────────┐
│  BACKUP STRATEGY                                              │
└──────────────────────────────────────────────────────────────┘

PostgreSQL:
├─ Automated daily backups (3am UTC)
├─ Retention: 30 days
├─ Stored: Hetzner Backup Storage + S3
├─ Encryption: AES-256
└─ Tested restore: Monthly

Redis:
├─ RDB snapshots every 6 hours
├─ AOF (Append-Only File) enabled
└─ Retention: 7 days

Application Code:
├─ GitHub (version control)
└─ Docker images (registry)

Recordings & Files:
├─ S3-compatible storage
├─ Versioning enabled
└─ Lifecycle: 90 days retention

Recovery Time Objective (RTO): 1 hour
Recovery Point Objective (RPO): 24 hours

Disaster Recovery Plan:
1. Spin up new Hetzner server
2. Restore database from backup
3. Deploy Docker containers
4. Point DNS to new server
5. Validate all services operational