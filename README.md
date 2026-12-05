# AI-Sales-Agent
<img width="1630" height="721" alt="image" src="https://github.com/user-attachments/assets/bfea2895-0611-42bb-80c9-d21de3874d7e" />

An AI-powered sales assistant built with **n8n** and **OpenAI** that talks to customers on Facebook Messenger in Bangla, answers product questions, takes orders, and handles cancellation, return and complaint requests, all automatically.

**Live now on the Handsome Man Facebook page:** https://www.facebook.com/handsomemanbd

---

## What it does

- **Bangla sales conversation**: friendly, confident, human-like replies that recommend the right product and guide the customer toward an order.
- **Live product data**: prices, offers, warranty and product details are read from Google Sheets on every request, so updating the sheet updates the agent instantly (no prompt edits needed).
- **Order taking**: collects name, phone and address, calculates product price and delivery charge (inside / outside Dhaka), saves the order to a Google Sheet, and sends a formatted confirmation.
- **Multiple and follow-up orders**: handles extra quantity and combined totals correctly.
- **Cancel / change / return / problem requests**: logged to a separate sheet for the support team, with a clear reason and status.
- **Voice message support**: customer voice messages are downloaded, transcribed, and answered like normal text.
- **Image understanding**: customer photos are analysed with a vision model. The agent can recognise one of the shop's products from a photo, or suggest a product for a visible skin or hair concern.
- **Human handover**: if a human agent replies manually in the page inbox, the bot stays quiet for that customer.
- **Error alerts**: failures in the pipeline are sent to Telegram.

---

## Architecture

```
Facebook Messenger
        │  (webhook)
        ▼
      n8n  ──►  Filter (own/echo messages, human-reply check, old messages)
        │
        ├── Text   ───────────────┐
        ├── Voice  ► Transcribe ──┤
        ├── Image  ► Vision match ┤
        └── Video  ► Polite reply │
                                  ▼
                    AI Agent (OpenAI + memory)
                      ├── Tool: Product price list   (Google Sheets, read)
                      ├── Tool: Order Sheet          (Google Sheets, append)
                      └── Tool: Cancel/Change Sheet  (Google Sheets, append)
                                  │
                                  ▼
                       Reply via Messenger Send API
```

## Tech stack

| Layer | Technology |
|---|---|
| Workflow automation | n8n |
| LLM | OpenAI (GPT-4.1 for chat, GPT-4o for vision) |
| Speech-to-text | OpenAI transcription API |
| Memory | n8n Window Buffer Memory (per customer), PostgreSQL |
| Data store | Google Sheets, PostgreSQL |
| Channel | Facebook Messenger (Meta Graph API), Whatsapp |
| Alerts | Telegram Bot |

---

## Get the full pipeline

The complete n8n workflow (prompt, nodes, sheet templates and setup guide) is not published in this repository.

**To get the full pipeline, contact:** prinommojumder@gmail.com

---

## Author

**Prinom Mojumder** – AI-Automation Engineer
- Email: prinommojumder@gmail.com
- GitHub: https://github.com/Prinom2000
- Portfolio: https://prinom2000.github.io/
- LinkedIn: https://linkedin.com/in/prinom
- Whatsapp: +8801610982021
