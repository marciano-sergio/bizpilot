# BizPilot — Screenshots & Visual Assets Guide

*Descriptions of screenshots to capture for the Devpost submission*

---

## Required Screenshots (Devpost allows up to 6)

### Screenshot 1: "Customer Conversation — Appointment Booking"
**What to capture:**
- ASI:One chat interface showing a complete booking flow
- Customer asks about service → BizPilot answers with prices → Customer picks time → Confirmation message with all details (service, date, time, location, price)
- Should show at least 4-5 message exchanges
- Language: Portuguese (shows local market relevance)

**Key elements visible:**
- Natural conversational tone with emojis
- Structured booking confirmation with checkmarks
- Multiple time slot options offered
- ASI:One branding visible

**Filename:** `screenshot-booking-flow.png`

---

### Screenshot 2: "BANT Lead Qualification Scoring"
**What to capture:**
- A conversation where a customer reveals high-intent signals
- Overlay or side panel showing the BANT score breakdown:
  ```
  🔴 HOT LEAD — Score: 92/100
  Budget:    ████████████████████░░ 22/25
  Authority: █████████████████████ 25/25
  Need:      █████████████████████ 25/25
  Timeline:  ████████████████████░ 20/25
  ```
- Can be created as a mockup graphic combining the chat + scoring visualization

**Key elements visible:**
- The BANT categories clearly labeled
- Color-coded lead grade (red = hot)
- Score numbers
- Connection between conversation context and scoring

**Filename:** `screenshot-bant-scoring.png`

---

### Screenshot 3: "Multi-Language Detection"
**What to capture:**
- Side-by-side or sequential showing:
  - Left: Customer writes in Portuguese → BizPilot responds in Portuguese
  - Right: Customer writes in English → BizPilot responds in English
- Same business, different customers, different languages
- Show cultural adaptation (warm/informal PT vs. professional/friendly EN)

**Key elements visible:**
- Clear language difference in customer messages
- BizPilot's natural response in each language
- Cultural nuances (emoji usage, greeting style)

**Filename:** `screenshot-multilanguage.png`

---

### Screenshot 4: "Daily Digest — Owner's Morning Briefing"
**What to capture:**
- The full daily digest message as it would appear to the owner
- Include: conversation count, hot/warm leads, bookings, cancellations, today's schedule, actionable insight
- Format it as a clean, structured message

**Key elements visible:**
- Morning greeting
- Key metrics with emojis
- Hot lead callouts with action items
- Today's appointment schedule
- Weekly summary line
- The insight recommendation

**Filename:** `screenshot-daily-digest.png`

---

### Screenshot 5: "Follow-Up Queue"
**What to capture:**
- A list/visualization of the follow-up pipeline
- Multiple leads at different stages:
  - 🔴 Hot lead — follow-up in 2 hours
  - 🟡 Warm lead — follow-up tomorrow
  - 🔵 Cold lead — follow-up in 7 days
- Show automated message being sent

**Key elements visible:**
- Color-coded lead statuses
- Countdown timers or scheduled times
- Lead names and interested services
- BANT scores next to each lead

**Filename:** `screenshot-followup-queue.png`

---

### Screenshot 6: "Architecture / How It Works"
**What to capture:**
- Clean flow diagram showing the BizPilot system architecture:
  ```
  Customer Message → BizPilot Agent (ASI:One)
                         ↓
                   Intent Detection
                    ↙    ↓    ↘
                FAQ  Booking  Lead
                 ↓      ↓      ↓
              Answer  Schedule Qualify
                 ↓      ↓      ↓
                   CRM + Follow-up
                         ↓
                   Owner Digest
  ```
- Professional diagram style (use Figma, Excalidraw, or draw.io)

**Key elements visible:**
- ASI:One as the central platform
- All 5 modules visible
- Data flow arrows
- Clean, modern design

**Filename:** `screenshot-architecture.png`

---

## Visual Style Guide

- **Colors:** Use a professional palette — dark backgrounds with accent colors (teal/blue for BizPilot brand)
- **Fonts:** Clean sans-serif (Inter, Roboto, or similar)
- **Annotations:** Add callout boxes pointing to key features with brief labels
- **Branding:** Include "Built on ASI:One" somewhere visible
- **Resolution:** Minimum 1920x1080 for each screenshot

---

## Tools for Creating Screenshots

1. **Real conversations:** Use ASI:One's actual chat interface
2. **Mockups:** Figma (free) for polished chat UI mockups
3. **Diagrams:** Excalidraw (excalidraw.com) for architecture
4. **Overlays:** Canva for adding BANT score overlays and annotations
5. **Screen capture:** CleanShot X (Mac) or ShareX (Windows)

---

## Devpost Gallery Order

1. Architecture diagram (sets context)
2. Customer booking flow (core value prop)
3. BANT scoring (unique differentiator)
4. Multi-language (accessibility angle)
5. Follow-up queue (automation value)
6. Daily digest (owner empowerment)
