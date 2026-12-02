# HAPS — AI booking & payments for a heart-care practice

**Live:** [haps.pk](https://haps.pk) · **Built and run by:** Muhammad Adnan Dar ([Infinity AI](https://github.com/Dar066))

> Source code is private (client project). This repository is a public case study of what was built and how it works.

HAPS (Heart Attack Prevention System) is a cardiology practice in Lahore, Pakistan. Patients book and pay for consultations on **WhatsApp or the website**, an **AI assistant** answers their questions, and the doctor sees every booking and payment on one **dashboard**.

---

## The problem

- Patients message at all hours asking about services, fees and timings.
- Bookings were handled by hand, and unpaid reservations blocked real slots.
- The doctor needed one place to see who booked, for what, and whether they paid.

## What I built

| Part | What it does |
| --- | --- |
| **WhatsApp AI assistant** | Answers questions about services, fees and timings, then books an appointment in the chat |
| **Website booking** | The same booking flow on haps.pk, so patients get one experience wherever they start |
| **Pay & Confirm** | Sends a payment link; an unpaid booking is held 30 minutes, then released |
| **Confirmations** | Once paid, the booking is confirmed and the patient gets a WhatsApp confirmation (Meta-approved template) |
| **Doctor dashboard** | Password-protected view of all bookings, appointment types and paid / unpaid status |
| **Voice agent (beta)** | Takes bookings over the phone and sends the payment link to the caller's WhatsApp |

## How a booking flows

```
Patient (WhatsApp or website)
        │
        ▼
AI assistant answers questions ──► picks a free slot (earliest slot ≥ 1 hour ahead)
        │
        ▼
Booking saved as "pending payment" ──► Pay & Confirm link sent
        │                                   │
        │                        not paid in 30 min ──► slot released
        ▼
Payment received ──► status "confirmed" ──► WhatsApp confirmation
        │
        ▼
Doctor dashboard shows the booking as paid
```

## Stack

| Layer | Technology |
| --- | --- |
| Backend | Python, FastAPI (on Render) |
| Database | Supabase (PostgreSQL) |
| Messaging | Twilio WhatsApp Business API, Meta-approved content templates |
| AI (chat) | Groq (Llama) for WhatsApp replies |
| AI (voice) | OpenAI (gpt-4.1-mini, gpt-4o-mini-transcribe), Azure Speech, LiveKit |
| Payments | PayFast integration (sandbox-tested) |
| Frontend | Static site on Vercel |
| Security / DNS | Cloudflare (SSL, DNS, WAF) |

## Design decisions

- **Business rules live in code, not in the prompt.** The 30-minute payment hold and the 1-hour minimum lead time are enforced by the backend, so the AI cannot book a slot the practice can't serve.
- **One flow for every channel.** Website and WhatsApp bookings follow the same Pay & Confirm steps and land in the same table.
- **Grounded answers.** The assistant answers from the practice's real services, prices and hours, not from general knowledge.
- **Model choice by job.** Groq for fast, low-cost chat replies; a paid OpenAI model for the voice agent after the free tier's rate limits became a problem.
- **Built for how people actually call.** The voice agent was tuned and tested on phones on speakerphone, since that is how most patients call.

## My role

Sole developer: requirements with the doctor, architecture, backend, integrations, WhatsApp template approval, deployment and ongoing support.

## Screenshots

**HAPS website (haps.pk)**

![HAPS website](screenshots/haps-home.png)

**Payments**

![HAPS payments](screenshots/haps-payments.png)

**Bookings (test data)**

![HAPS bookings](screenshots/haps-bookings.png)

---

**Contact:** Muhammad Adnan Dar · [LinkedIn](https://www.linkedin.com/in/muhammad-adnan-dar-51951a141/) · [GitHub](https://github.com/Dar066)
