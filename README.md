# 🚚 AI Freight Workflow Automation | Telegram Bot · Make.com · Google Sheets · Gmail

A full-stack freight and delivery workflow automation system built with **Make.com**, **Telegram Bot API**, **Google Sheets**, and **Gmail API**. The system automates freight operations end-to-end — from load intake and dispatch to invoicing, payment confirmation, BOL handling, and delivery updates.

---

## 📸 Workflow Overview

![Freight Automation Workflow](./workflow-screenshot.jpg)

---

## ⚙️ Tech Stack

| Tool | Role |
|------|------|
| **Make.com** | Core workflow automation engine |
| **Telegram Bot API** | Command-based interface for dispatch teams |
| **Google Sheets API** | Real-time data storage and status tracking |
| **Gmail API** | Automated customer email notifications |

---

## 🔧 Key Features

- **Command-based load management** via Telegram triggers:
  - `/send_bol` — Upload and distribute Bill of Lading documents
  - `/invoice_sent` — Trigger invoice tracking workflows
  - `/payment_received` — Trigger payment authorization and confirmation
  - `/deliveryeta` — Send real-time delivery ETA updates to customers

- **Automated BOL processing** — Upload handling, parsing, and routing
- **Customer email notifications** — Auto-triggered via Gmail API on key events
- **Payment authorization logic** — Validation checks before confirming payments
- **Role-based task routing** — Dispatch team assignments based on load type
- **Error prevention logic** — Validation guards against incorrect data entry
- **Reporting workflows** — Pending tasks, active loads, and accounting summaries

---

## 📊 Results & Impact

- ✅ Reduced manual coordination time across freight operations
- ✅ Eliminated repetitive data entry for dispatch and accounting teams
- ✅ Improved real-time visibility into load status from dispatch to delivery
- ✅ Centralized communication between drivers, dispatch, and customers
- ✅ Scalable architecture — easily extendable to new freight routes and roles

---

## 🗂️ Workflow Architecture

The automation is built on a **Main Telegram Command Listener** scenario in Make.com that branches into parallel workflow paths based on incoming commands:

```
Telegram Command Received
        │
        ├── /send_bol        → Parse BOL → Store in Sheets → Email Customer
        ├── /invoice_sent    → Log Invoice → Notify Accounting
        ├── /payment_received → Validate Payment → Authorize → Update Sheets
        ├── /deliveryeta     → Fetch ETA → Notify Customer via Telegram + Email
        └── Reporting        → Pull active loads → Format report → Send to admin
```

---

## 🚀 Built By

**Rodiyyah Yusuf** — Automation & AI Workflow Specialist  
🔗 [Portfolio](https://rodiyahautom8.lovable.app/) · [GitHub](https://github.com/rodiyyahyusuf-svg) · [Upwork](https://www.upwork.com/freelancers/~019bd5ec550205ff1c)

---

*Built as a client delivery on Upwork. All credentials and API keys are excluded from this repository.*
