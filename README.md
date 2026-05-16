[README_ZanzibarBlu.md](https://github.com/user-attachments/files/27855376/README_ZanzibarBlu.md)
# Zanzibar Blu — Multi-Agent AI Reservation System

> Multi-agent AI platform automating hospitality reservations and customer support operations. Integrates natural language understanding, dynamic availability logic, and backend booking workflows — reducing staff workload while improving guest response times.

---

## What It Does

Zanzibar Blu replaces manual front-desk reservation handling with a 24/7 AI system that can take bookings, answer guest questions, check availability, and manage the full reservation lifecycle — without human intervention.

Guests interact through natural conversation. The AI handles the rest.

---

## Tech Stack

| Layer | Technology |
|---|---|
| LLM | Claude API (Anthropic) |
| Voice AI | Vapi.ai |
| Telephony | Twilio |
| Automation | Make.com |
| Backend | REST APIs / Webhooks |
| Memory | Conversation state management |
| Integrations | Booking system webhooks |

---

## Architecture Overview

```
Inbound Guest Contact (Voice / Chat)
        ↓
  Vapi Voice Agent OR Chat Interface
        ↓
  Intent Classification
  ┌─────────────────────────────────┐
  │  Make Reservation               │
  │  Check Availability             │
  │  Modify / Cancel Booking        │
  │  Answer FAQ                     │
  │  Escalate to Human              │
  └─────────────────────────────────┘
        ↓
  Dynamic Availability Logic
        ↓
  Booking Workflow Execution (via webhook)
        ↓
  Confirmation sent to Guest
        ↓
  CRM / Calendar Updated
```

---

## Key Features

- **24/7 Availability** — handles reservations and guest inquiries around the clock without staff
- **Multi-Agent Routing** — separate agents handle reservations, support, and escalation with clean handoff logic
- **Voice AI Integration** — natural phone conversations powered by Vapi and Twilio
- **Dynamic Availability** — real-time availability checks integrated into the booking flow
- **Automated Confirmations** — booking confirmations sent automatically on successful reservation
- **Human Escalation** — graceful handoff to staff for complex or sensitive requests
- **Conversation Memory** — context retained across the full guest interaction

---

## Results / Impact

- Automated 100+ customer interactions weekly
- Eliminated dependency on manual front-desk availability for routine reservations
- Reduced guest response time from hours to seconds
- Zero missed bookings during off-hours

---

## Project Status

Production-deployed for hospitality client. Live and handling real guest interactions.

---

## Contact

Built by **Averyon Coffey** — [acaidev.org](https://acaidev.org) · [coffeyaveryon@gmail.com](mailto:coffeyaveryon@gmail.com)
