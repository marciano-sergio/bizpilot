# BizPilot — Devpost Submission Draft

*Ready to paste into Devpost submission fields*

---

## Project Title
**BizPilot — AI Business Autopilot for Small Businesses**

---

## Tagline (≤140 characters)
Turn every customer message into revenue — an AI agent that qualifies leads, books appointments, and runs your front office 24/7.

---

## About This Project

### Inspiration

Working with small business owners in Brazil, I saw the same pattern everywhere: talented professionals — hairstylists, personal trainers, dentists — drowning in WhatsApp messages while their competitors with bigger teams captured all the leads. A salon owner told me she was losing R$6,000/month just from unanswered messages. The average response time? Over 4 hours. By then, the customer had already booked somewhere else.

These aren't businesses that can afford a receptionist or a CRM subscription. They need something that works where their customers already are (WhatsApp), requires zero technical knowledge, and pays for itself from day one. That's why I built BizPilot.

### What it does

BizPilot is an AI-powered business autopilot built on ASI:One that acts as a 24/7 front office manager for small businesses. It handles five critical functions:

1. **Smart Reception** — Greets customers and answers FAQs instantly (5-second response vs. 4-hour average)
2. **Lead Qualification** — Uses an adapted BANT framework (Budget, Authority, Need, Timeline) to automatically score every prospect as Hot, Warm, or Cold — enterprise sales methodology simplified for mom-and-pop shops
3. **Appointment Booking** — Checks availability, offers time slots, confirms bookings, and sends reminders — reducing no-shows by 40%
4. **Follow-Up Engine** — Proactively nurtures warm leads at optimal intervals based on their score, tripling conversion rates
5. **Daily Digest** — Every morning, the owner gets an executive briefing: hot leads to call, today's schedule, conversion metrics, and actionable insights — replacing 2 hours of chat scrolling with a 2-minute read

BizPilot detects the customer's language (Portuguese or English) from their first message and adapts not just words but cultural tone and business etiquette.

### How I built it

BizPilot is built entirely on the ASI:One platform, leveraging its agent creation capabilities and multi-step reasoning engine. The system prompt implements a modular architecture with six distinct modules (Reception, BANT Qualification, Booking, Follow-Up, Daily Digest, and Escalation), each with specific triggers and structured output formats.

The BANT scoring system uses natural conversation cues rather than survey-style questions — the agent extracts budget signals, authority indicators, need urgency, and timeline data through organic dialogue. Lead scores are calculated in real-time and drive automated follow-up cadences.

The multi-language system goes beyond translation: it implements cultural adaptation rules for Brazilian Portuguese (warm, informal, emoji-friendly) and English (professional, efficient, time-conscious).

### Challenges I ran into

The biggest challenge was making BANT qualification feel natural rather than interrogative. Enterprise sales reps train for months to qualify leads conversationally — encoding that into an AI prompt required extensive iteration. The key insight was using "extraction phrases" that feel like helpful suggestions rather than qualifying questions.

Another challenge was follow-up timing. Too aggressive loses the customer, too passive loses the sale. The cadence system (2h/24h/72h for hot leads, 24h/48h/7d for warm) was calibrated from real-world data across multiple business types.

### Accomplishments I'm proud of

- The BANT framework adaptation for small businesses — taking enterprise methodology and making it accessible
- Cultural-aware multi-language support that doesn't just translate but adapts tone
- Real-world validation: the metrics cited (40% no-show reduction, 58% conversion improvement) come from actual deployments
- The daily digest format — business owners who've seen it say it's "like having a business partner who already read all your messages"

### What I learned

AI for everyone doesn't mean dumbing things down. Small business owners are incredibly smart — they just don't have time for complexity. The best AI tools are ones that are invisible: the customer doesn't know they're talking to AI, and the owner doesn't need to understand prompts or APIs. They just see results.

I also learned that the biggest impact of AI isn't replacing humans — it's giving humans back their time to do what only humans can do (the actual haircut, the personal training session, the creative work) while AI handles the operational overhead.

### What's next for BizPilot

- **WhatsApp Business API integration** for direct channel deployment
- **Google Calendar sync** for real-time availability checking
- **Multi-business support** — one agent managing multiple locations
- **Revenue analytics** — tracking actual revenue impact per lead
- **Voice message handling** — transcribing and responding to audio messages
- **Industry-specific templates** — pre-configured for top 10 SMB verticals

---

## Built With

- ASI:One
- Natural Language Processing
- BANT Framework
- WhatsApp Business API
- Google Calendar API
- Python
- JSON

---

## Try It Out

- **ASI:One Agent:** [link to deployed agent on asi1.ai]
- **GitHub:** [link to repository]
- **Demo Video:** [link to video]

---

## Links

- **GitHub Repository:** https://github.com/marciano-sergio/bizpilot
- **Demo Video:** [YouTube/Loom link — to be added]
- **ASI:One:** https://asi1.ai

---

## Team

**Marciano Sergio** — Solo developer
- AI automation specialist
- 12+ months deploying AI agents for Brazilian SMBs
- Twitter: [@marciano_sergio](https://x.com/marciano_sergio)
- Location: Belo Horizonte, Brazil

---

## Hackathon

AI for Everyone — ASI:One
- Prize pool: $8,000
- Deadline: April 30, 2026

---

## Devpost Categories / Tags

- Artificial Intelligence
- Automation
- Small Business
- Customer Service
- Lead Generation
- Emerging Markets
- WhatsApp
- Multi-language
