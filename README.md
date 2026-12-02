<p align="center">
  <img src="./docs/hero-banner.svg" alt="Snooker Parlour Operations and Camera-Verified Billing" width="100%">
</p>

# 🎱 Snooker Parlour Operations & Camera-Verified Billing System
**Computer Vision & Edge-to-Cloud System Architecture Case Study**

[![Domain](https://img.shields.io/badge/Domain-Computer_Vision-1F8A63?style=flat-square)]()
[![Architecture](https://img.shields.io/badge/Architecture-Edge_to_Cloud-F5B93E?style=flat-square)]()
[![Model License](https://img.shields.io/badge/Model_License-Apache_2.0-4C8DF6?style=flat-square)]()

> **Document Type:** End-to-End Product & System Architecture Case Study  
> **Primary Focus:** B2B Operations, Automated Session Billing & Revenue Assurance for Snooker Parlours

<p align="center">
  <a href="./Snooker_Parlour_Operations_Case_Study.pdf">
    <img src="https://img.shields.io/badge/📄_Read_the_Full_Case_Study-PDF,_5_pages-C2474B?style=for-the-badge" alt="Read the full case study (PDF)">
  </a>
</p>

---

## Contents
1. [Executive Summary](#1-executive-summary)
2. [Stakeholder Problems & Impact](#2-stakeholder-problems--impact)
3. [System Architecture (Edge-to-Cloud)](#3-system-architecture-edge-to-cloud)
4. [Computer Vision Design & AI Trade-Offs](#4-computer-vision-design--ai-trade-offs)
5. [Fair Billing (60 + 5 Rule) & Fraud Controls](#5-fair-billing-60--5-rule--fraud-controls)
6. [Planned Technology Stack & Cloud Economics](#6-planned-technology-stack--cloud-economics)
7. [Full Case Study (PDF)](#7-full-case-study-pdf)
8. [Repository Contents](#8-repository-contents)

---

## 1. Executive Summary
Snooker parlours run a time-billed business that relies heavily on manual timers, handwritten notebooks, and staff honesty. When owners step away from the counter, unrecorded walk-in games, forgotten stop-timers, and altered ledger entries lead to direct revenue loss.

**Core Idea:** Instead of asking parlour owners to buy expensive smart tables or dedicated GPU hardware, this system connects to their **existing CCTV cameras as an independent witness**. A lightweight edge agent on the counter PC detects actual snooker ball movement, driving automated session timing, fair `60 + 5` minute billing, an uneditable audit ledger, and a real-time mobile owner dashboard.

---

## 2. Stakeholder Problems & Impact

| Stakeholder | Core Pain Point | How This System Solves It |
| :--- | :--- | :--- |
| **Parlour Owner** | Cannot leave the shop due to fear of unbilled cash sessions and edited notebooks. | Remote mobile dashboard with live table status and automated camera-vs-cash reconciliation alerts. |
| **Counter Staff** | Forget to start/stop timers during busy hours; honest staff lack proof against suspicion. | Automatic play detection and immutable timestamps protect honest staff and prevent missed bills. |
| **Customers** | Travel to find tables full; counter arguments over exact play time ("I only played 45 mins"). | Live slot availability web app plus timestamped start/end snapshot proof for dispute resolution. |
| **Business Operations** | No visibility into peak vs. dead hours or multi-center performance. | Automated daily/monthly PDF & Excel analytics across all branches from one login. |

---

## 3. System Architecture (Edge-to-Cloud)

![System Architecture](./docs/system-architecture.svg)

### Why Edge-to-Cloud Split?
1. **Local Edge Processing (Parlour Counter PC):** Video stays inside the parlour's local network for privacy and zero bandwidth strain. Only lightweight JSON status events (`<1 KB`) are sent over HTTPS to the cloud (~30ms latency).
2. **Central Cloud Brain (AWS Lightsail — Mumbai):** Manages the `60 + 5` billing state machine, PostgreSQL database, customer slot bookings, and pushes live updates to the owner's mobile browser in under 1 second via WebSockets.
3. **Offline Resilience:** If parlour internet disconnects, the edge agent buffers timestamped events locally and syncs automatically once connectivity returns.

### From Camera Event to Owner Dashboard

![Cloud Push Flow](./docs/cloud-push-flow.svg)

---

## 4. Computer Vision Design & AI Trade-Offs

![Edge Vision Pipeline](./docs/edge-vision-pipeline.svg)

### Key Engineering Decisions
* **Tracking Balls Instead of People:** Players frequently lean near neighboring tables after finishing a game. Isolating the **green snooker cloth (HSV color mask)** and measuring **ball displacement** between periodic snapshots ensures only actual play triggers billing.
* **Scheduled Snapshots vs. 24/7 Video Streaming:** Instead of running heavy 30 FPS inference continuously, `FFmpeg` pulls single keyframes every **5–10 minutes** during normal play and every **1–2 minutes** near the 60-minute mark—allowing the entire pipeline to run smoothly on an existing counter PC CPU.
* **Two-Tier Detection Cascade (Classical CV + AI Fallback):**
  * **Tier 1 (Primary):** Fast `OpenCV` HSV cloth masking + coordinate displacement tracking for standard lighting.
  * **Tier 2 (AI Fallback):** Lightweight `YOLOX` / `RT-DETR` object detection (via ONNX Runtime) triggered when dim lighting, lamp glare, or shadows degrade pixel differencing.
* **Commercial License Safety:** Avoided AGPL-3.0 models (such as Ultralytics YOLO) for commercial deployment, standardizing on **Apache 2.0** licensed models (`YOLOX` / `RT-DETR`).

### How Movement Is Measured

![Ball Displacement Math](./docs/ball-displacement-math.svg)

---

## 5. Fair Billing (`60 + 5` Rule) & Fraud Controls

![60 + 5 Billing Lifecycle](./docs/billing-lifecycle.svg)

### Deterministic Session Lifecycle
* **Minutes 0–60 (`OCCUPIED`):** Flat 60-minute base block starts automatically upon verified ball movement.
* **Minutes 60–65 (`GRACE`):** Free 5-minute pack-up window. Sessions ending here bill strictly 60 minutes.
* **Minutes 65+ (`OVERTIME`):** Prompts staff to confirm a 30-minute extension block, billing strictly to the **last-seen active play timestamp** (never charging for ball racking/pack-up).
* **Auto-Release:** After **3 consecutive quiet checks**, the system finalizes the bill, logs an immutable record, and opens the table for walk-ins and online bookings.

![Auto-Release Flow](./docs/auto-release-flow.svg)

### Database-Enforced Integrity
* **Append-Only Audit Ledger:** Staff roles can only insert records; `UPDATE` and `DELETE` permissions are blocked at the PostgreSQL level.
* **Zero Double-Bookings:** PostgreSQL time-range exclusion constraints prevent walk-ins and prepaid online bookings (via Razorpay) from overlapping on the same table.

---

## 6. Planned Technology Stack & Cloud Economics

* **Edge Vision:** Python, FFmpeg (RTSP), OpenCV, ONNX Runtime (`YOLOX` / `RT-DETR` Apache 2.0)
* **Cloud Backend & Database:** FastAPI, APScheduler, WebSockets, PostgreSQL, AWS S3 / Cloudflare R2
* **Frontend & Integrations:** React (PWA), Tailwind CSS, Razorpay (UPI/Refunds), WhatsApp Business Cloud API
* **Infrastructure Economics:** Hosted on a single containerized **AWS Lightsail (Mumbai)** instance (~₹1,000–₹1,300/month), supporting multiple parlours at ₹2,500–₹4,500/month per venue with ~80%+ gross margin.

---

## 7. Full Case Study (PDF)

The complete 4-page write-up covers the product thinking, architecture, computer vision trade-offs, billing rules and the business model in more depth than this README.

<p align="center">
  <a href="./Snooker_Parlour_Operations_Case_Study.pdf">
    <img src="https://img.shields.io/badge/📄_Open_the_PDF-Snooker_Parlour_Operations_Case_Study-C2474B?style=for-the-badge" alt="Open the PDF">
  </a>
</p>

> 📎 **Place your PDF here:** save it in the repository root as `Snooker_Parlour_Operations_Case_Study.pdf` so both buttons above work.

**Inside the PDF**

| Page | Covers |
| :--- | :--- |
| 1 | Problem, stakeholders and the core idea |
| 2 | Edge-to-cloud architecture and data flow |
| 3 | Computer vision pipeline and AI trade-offs |
| 4 | Billing rules, fraud controls, stack and economics |

---

## 8. Repository Contents

```text
snooker-parlour-ops-case-study/
├── README.md                                     # Case study summary & architectural decisions
├── Snooker_Parlour_Operations_Case_Study.pdf     # Complete 4-page technical & business case study
└── docs/                                         # Visual architecture & workflow diagrams
    ├── hero-banner.svg
    ├── system-architecture.svg
    ├── cloud-push-flow.svg
    ├── edge-vision-pipeline.svg
    ├── ball-displacement-math.svg
    ├── billing-lifecycle.svg
    └── auto-release-flow.svg
```
