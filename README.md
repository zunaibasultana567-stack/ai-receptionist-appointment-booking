# 📞 AI Receptionist: Appointment Booking API (n8n)

![AI Voice Receptionist banner](receptionist-banner.jpg)

The booking backend for an AI receptionist (voice agent or chatbot). It exposes two webhooks: one to **check if a time slot is free**, and one to **book the appointment**. Bookings go into Google Calendar and are recorded in Google Sheets.

Built with **n8n**, **Google Calendar** and **Google Sheets**.

---

## ✨ What it does

- 🔍 **Check availability:** the AI receptionist sends a date and time, and the workflow checks Google Calendar and replies "available" or "already booked"
- 📅 **Book appointment:** creates the event in Google Calendar
- 📝 **Records every booking** in Google Sheets
- ✅ **Sends a confirmation response** back to the AI receptionist so it can tell the caller

## 🔄 How it works

```
Webhook 1: Check slot
      │
      ▼
Check existing appointments (Google Calendar)
      │
  Slot free?
   ├── Yes → Respond: slot available
   └── No  → Respond: slot booked

Webhook 2: Book slot
      │
      ▼
Create calendar event → Save to Google Sheets → Respond: booking confirmed
```

### 🧩 Workflow in n8n

![AI Voice Receptionist n8n workflow](receptionist-workflow.png)

## 🎬 Demo Video

▶️ **[Watch the demo video](receptionist-demo.mp4)**

## 🛠️ Tech Stack

| Tool | Used for |
|---|---|
| n8n | Workflow automation and webhooks |
| Google Calendar | Availability check and event creation |
| Google Sheets | Booking records |

## 🚀 How to use

1. Import `workflow.json` into n8n (**Workflows → Import from file**).
2. Add your Google Calendar and Google Sheets credentials.
3. Replace `YOUR_CALENDAR` and `YOUR_SHEET_ID` with your own.
4. Activate the workflow and connect the two webhook URLs to your AI receptionist (voice agent or chatbot).

> 🔒 All credentials, calendar IDs and sheet IDs have been removed from this file.

---

Built by **[Zunaiba Sheikh](https://github.com/zunaibasultana567-stack)** · [Portfolio](https://zunaiba-portfolio-new.vercel.app) · [LinkedIn](https://www.linkedin.com/in/zunaiba-sheikh)
