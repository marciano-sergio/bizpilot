# BizPilot — Demo Script (3-5 Minutes)

*Step-by-step walkthrough for recording the hackathon demo video*

---

## 🎬 Pre-Recording Setup

- **Platform:** ASI:One (asi1.ai) — agent already configured with BizPilot system prompt
- **Business scenario:** "Bella Studio" — a beauty salon in Belo Horizonte, Brazil
- **Tools visible:** ASI:One chat interface
- **Resolution:** 1080p minimum
- **Audio:** Clear voiceover (can be recorded after)

---

## SCENE 1: Introduction (30 seconds)

### On Screen:
- Title card: **"BizPilot — AI Business Autopilot for Small Businesses"**
- Subtitle: "Built on ASI:One for the AI for Everyone Hackathon"

### Voiceover Script:
> "Small business owners spend 6 to 8 hours every week answering the same questions on WhatsApp. 40% of their leads go cold because they can't respond fast enough. BizPilot changes that. It's an AI agent built on ASI:One that acts as a 24/7 front office manager — handling customer interactions, qualifying leads, booking appointments, and giving the owner a daily briefing. Let me show you how it works."

---

## SCENE 2: Customer Interaction — Booking an Appointment (60 seconds)

### On Screen:
- ASI:One chat interface with BizPilot agent
- Label: "Customer View — WhatsApp Simulation"

### Live Demo Conversation:

**Customer:** "Oi, boa tarde! Quanto custa um corte de cabelo?"

**BizPilot responds:**
> "Boa tarde! 😊 Que bom que entrou em contato com a Bella Studio! Nosso corte de cabelo feminino é R$80 e o masculino R$50. Você gostaria de agendar um horário?"

**Customer:** "Quero sim! Feminino. Tem horário amanhã de tarde?"

**BizPilot responds:**
> "Tenho sim! Amanhã de tarde tenho disponível:
> 📅 14:00
> 📅 15:30
> 📅 17:00
> Qual fica melhor pra você?"

**Customer:** "15:30 tá perfeito!"

**BizPilot responds:**
> "✅ Reservado!
> 📋 Serviço: Corte feminino
> 📅 Data: Amanhã, [date]
> ⏰ Horário: 15:30
> 📍 Rua das Flores, 123 — Savassi
> 💰 Valor: R$80
>
> Amanhã de manhã te mando um lembrete! Precisa de mais alguma coisa?"

### Voiceover:
> "In under 30 seconds, the customer got their question answered, saw available times, and booked an appointment. No waiting, no back-and-forth, no missed messages. And this works 24/7 — even at midnight."

---

## SCENE 3: Lead Qualification with BANT (60 seconds)

### On Screen:
- New conversation in ASI:One
- Label: "Lead Qualification — BANT Framework in Action"

### Live Demo Conversation:

**Customer:** "Hi, I'm interested in your hair coloring services. What options do you have?"

*[Note: Customer writes in English — BizPilot detects and responds in English]*

**BizPilot responds:**
> "Hi there! Great to hear from you! 🎨 At Bella Studio, we offer several coloring options:
> • Balayage — R$250
> • Full highlights — R$200
> • Root touch-up — R$120
> • Fashion colors — R$300
> Which one catches your eye?"

**Customer:** "The balayage looks great. Is that the final price? I'm getting married next month and want to look perfect!"

**BizPilot responds:**
> "Congratulations on the wedding! 🎉 Yes, R$250 is the final price for balayage. For brides, I'd also recommend our bridal package — balayage + treatment + styling for R$400. Would you like to book a consultation this week so we can plan the perfect look for your big day?"

### Voiceover (with overlay showing BANT scoring):
> "Notice what just happened behind the scenes. BizPilot is scoring this lead using the BANT framework:
> - Budget: 22 out of 25 — she asked about price without objecting and is considering the premium package
> - Authority: 25 out of 25 — she's the bride, she's the decision maker
> - Need: 25 out of 25 — wedding preparation, very specific need
> - Timeline: 20 out of 25 — next month, clear timeline
>
> Total score: 92 — that's a Hot Lead. The owner gets an instant notification."

### On Screen:
- Show BANT score overlay:
  ```
  🔴 HOT LEAD — Score: 92/100
  Budget:    ████████████████████░░ 22/25
  Authority: █████████████████████ 25/25
  Need:      █████████████████████ 25/25
  Timeline:  ████████████████████░ 20/25
  ```

---

## SCENE 4: Follow-Up Automation (45 seconds)

### On Screen:
- Split screen: left shows conversation timeline, right shows follow-up queue
- Label: "Automated Follow-Up Engine"

### Voiceover:
> "But what about leads that don't book immediately? BizPilot doesn't let them slip away."

### Show Follow-Up Queue:
```
FOLLOW-UP QUEUE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔴 Maria Silva — Bridal balayage
   Score: 92 | Action: Send consultation times
   Follow-up: 2 hours ⏰

🟡 João Santos — Interested in haircut
   Score: 65 | Action: Send availability
   Follow-up: Tomorrow 10:00 AM ⏰

🟡 Ana Costa — Asked about prices
   Score: 55 | Action: Value message + offer
   Follow-up: 48 hours ⏰

🔵 Pedro Lima — "Just browsing"
   Score: 35 | Action: Monthly promo
   Follow-up: 7 days ⏰
```

### Show automated follow-up message being sent:
**BizPilot → João Santos (24h later):**
> "Oi João! Tudo bem? 😊 Lembrei que você perguntou sobre corte de cabelo. Essa semana ainda tenho horários bons na terça e quinta de tarde. Quer que eu reserve um pra você?"

### Voiceover:
> "Each follow-up is personalized, timed correctly based on lead temperature, and adds value — it's never a generic 'just checking in.' Hot leads get contacted within 2 hours. Warm leads within 24-48 hours. And the system automatically stops after 3 unreturned messages — no spamming."

---

## SCENE 5: Owner Daily Digest (45 seconds)

### On Screen:
- Show the daily digest message
- Label: "Owner's Morning Briefing — 8:00 AM"

### Show Daily Digest:
```
☀️ BOM DIA, CARLA! Aqui está seu resumo.

📊 RESUMO DE ONTEM
━━━━━━━━━━━━━━━━━
💬 Conversas: 12 total
🔴 Leads Hot: 2 → Maria Silva (noiva), Roberto Alves
🟡 Leads Warm: 5
📅 Agendamentos: 4 confirmados
❌ Cancelamentos: 0
📈 Taxa de conversão: 33%

🎯 AÇÕES PARA HOJE
━━━━━━━━━━━━━━━━━
1. Maria Silva — Noiva interessada em balayage,
   BANT 92. LIGAR HOJE! 📞
2. Roberto Alves — Quer pacote mensal barba,
   BANT 85. Enviar proposta.
3. 4 agendamentos confirmados para hoje.

📅 AGENDA DO DIA
━━━━━━━━━━━━━━━━━
09:00 — Juliana Mendes — Corte + Escova
10:30 — Fernanda Rocha — Coloração
14:00 — Lucas Martins — Corte masculino
15:30 — [NOVO] Ana Beatriz — Corte feminino
17:00 — [DISPONÍVEL]
18:00 — [DISPONÍVEL]

💡 INSIGHT
Terça e quinta são seus dias mais movimentados.
Considere abrir mais 2 horários nesses dias!

📊 SEMANA: 23 leads | 11 agendamentos | 48% conversão
```

### Voiceover:
> "Every morning at 8 AM, the business owner gets this digest. Instead of scrolling through 50 WhatsApp conversations, they get a 2-minute executive briefing. Hot leads to call, today's schedule, conversion metrics, and actionable insights. This owner went from spending 8 hours a week managing messages to spending 15 minutes a day making strategic decisions."

---

## SCENE 6: Closing — Impact & Call to Action (30 seconds)

### On Screen:
- Impact metrics animation:
  ```
  Response time:     4 hours → 5 seconds     ✅
  Lead capture:      60% → 95%               ✅
  Owner time saved:  6-8 hours/week           ✅
  No-show reduction: 40%                      ✅
  Conversion lift:   +58%                     ✅
  ```

### Voiceover:
> "BizPilot isn't a concept — it's built from real experience automating Brazilian small businesses. Response times go from hours to seconds. Lead capture jumps by 58%. Owners save 6 to 8 hours every week. And it's all built on ASI:One, making enterprise-grade customer management accessible to any small business owner. That's what AI for everyone really means. Try it at asi1.ai."

### Final Screen:
- **BizPilot** logo/text
- "Built on ASI:One"
- "AI for Everyone Hackathon 2026"
- GitHub link
- @marciano_sergio

---

## 🎯 Recording Tips

1. **Pace:** Don't rush. Let each response appear and give viewers time to read key parts
2. **Zoom:** Zoom into important elements (BANT score, digest highlights)
3. **Transitions:** Use simple fades between scenes
4. **Music:** Subtle background music (upbeat but not distracting)
5. **Captions:** Add subtitles since conversations are in Portuguese + English
6. **Total time target:** 3:30 — 4:00 minutes
7. **Tool:** OBS Studio for screen recording, or Loom for quick capture
