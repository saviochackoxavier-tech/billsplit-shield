# 🛡️ BillSplit Shield — Offline Receipt & Warranty Vault

[![Live Demo](https://img.shields.io/badge/Deploy-GitHub%20Pages-10b981?style=for-the-badge)](https://saviochackoxavier-tech.github.io/billsplit-shield/)
[![Zero Backend](https://img.shields.io/badge/Architecture-Single--File%20HTML5-0f172a?style=for-the-badge)](#architecture--structure)
[![Security](https://img.shields.io/badge/DOM%20Safety-0%20innerHTML-34d399?style=for-the-badge)](#security--privacy)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](#license)

**BillSplit Shield** is a fast, zero-backend **Receipt & Warranty Vault** delivered as a **single self-contained `index.html` file** (~62 KB). It tracks product warranties, 14-day return windows, serial numbers, store details, and service-center claim checklists completely inside your browser (`localStorage`)—with **zero sign-up, zero servers, and zero data leaving your device**.

---

## Table of Contents

- [What Is It?](#what-is-it)
- [Who Can Use It?](#who-can-use-it)
- [How It Solves Real-World Problems](#how-it-solves-real-world-problems)
- [Key Features](#key-features)
- [Workflow Flowchart](#workflow-flowchart)
- [3 Built-In Examples & Explanations](#3-built-in-examples--explanations)
- [Case Studies](#case-studies)
- [Architecture & Structure](#architecture--structure)
- [Quick Start & Deployment](#quick-start--deployment)
- [Security & Privacy](#security--privacy)
- [License](#license)

---

## What Is It?

Paper bills fade, email receipts get buried, and people miss warranty or return deadlines—paying out of pocket for repairs that should have been free.

**BillSplit Shield** fixes this with a dark-slate, glassmorphic vault that runs in any browser (even offline after loading once):

- Logs purchase dates, warranty durations, serial numbers, and store notes.
- Calculates exact **month-accurate expiry dates** (clamping `31 Jan + 1 month` to `28/29 Feb`).
- Surfaces live status pills: **`SAFE`** (emerald), **`DUE SOON`** (amber, ≤ 30 days left), and **`EXPIRED`** (rose).
- Generates a **print-ready Claim & Proof Sheet** and one-click clipboard summary for service centers.

---

## Who Can Use It?

- **Students & Everyday Shoppers:** Track laptops, earbuds, chargers, monitors, and power banks without losing invoice PDFs.
- **Households & Families:** Manage warranties for kitchen appliances, routers, washing machines, and home electronics in one shareable JSON backup.
- **Freelancers & Small Offices:** Keep a lightweight hardware asset warranty log with zero SaaS subscriptions or IT overhead.
- **Privacy-Conscious Users:** Everything stays local in `localStorage` under `billsplit-shield:v1` with optional JSON export/import.

---

## How It Solves Real-World Problems

| Problem | How BillSplit Shield Solves It |
| :--- | :--- |
| **Faded paper receipts & lost serial numbers** | Stores brand, serial number, store name, and receipt notes permanently in local browser storage with JSON backup. |
| **Missed 30-day warranty / 14-day return windows** | Automatically sorts items by urgency (soonest expiry first) and pulses `DUE SOON` badges before coverage ends. |
| **Unprepared service-center visits** | Built-in **3-step claim checklist** (Backup data → Bring original bill & box → Request job sheet) + clean `@media print` card. |
| **Heavy apps requiring logins or cloud sync** | Runs as a single 62 KB `index.html` file with zero backend, zero accounts, and instant keyboard search (`/`). |

---

## Key Features

- **Live Hero Summary Counters:** Tracks `Active` (`Safe + Due Soon`), `Due Soon`, and `Expired` items in real time over a dark slate-to-emerald glassmorphic header with an offline-safe Unsplash backdrop fallback.
- **Month-Accurate Warranty & Return Math:** Local-midnight date comparison prevents timezone drift; computes both total warranty expiry and a 14-day return window.
- **Quick Add Modal with Live Preview:** Instantly displays calculated expiry date, remaining days, and status badge as you type—with inline `role="alert"` validation.
- **Instant Search & Urgency Filtering:** Press **`/`** from anywhere to focus search (name, brand, serial, store, or note), press **`Esc`** to clear, or toggle **`All`** vs **`Due Soon (30d)`**.
- **Claim & Proof Sheet:** Full item breakdown, persistent 3-step service-center checklist, **two-tap Delete confirmation** (no intrusive browser popups), **Copy Claim Summary** (with Clipboard API + legacy fallback), and **`Print`** view that isolates only the claim card on paper.
- **One-Click Vault Backup & Restore:** **`Export All (JSON)`** writes a full timestamped vault snapshot; **`Import JSON`** validates file size (`2 MB` max), sanitizes every record, and deduplicates by both `id` and `name|serial|purchaseDate`.
- **Accessibility & GPU-Only Motion:** Full `aria-label` coverage, modal focus trap with `Escape` close, `prefers-reduced-motion` safety, and `translate3d` / `opacity` transitions.

---

## Workflow Flowchart

```text
  [ User Opens index.html ]
             |
             v
  [ Load localStorage ("billsplit-shield:v1") ]
      |-- Empty? --> Seed 3 Realistic Starter Items
      +-- Exists? -> Sanitize & Derive Expiry / Return Status
             |
             v
  [ Vault Dashboard ]
      |-- Search ("/") or Filter ("All" / "Due Soon 30d")
      |-- "+ Add Item" --> Validate & Save to localStorage
      |-- "Export All (JSON)" --> Download Full Vault Backup
      |-- "Import JSON" --> Validate, Sanitize & Deduplicate
      +-- Click Any Card
                |
                v
      [ Claim & Proof Sheet ]
          |-- View Serial, Store, Expiry & 14-Day Return Window
          |-- Tick 3-Step Service-Center Checklist (persisted)
          |-- "Copy Claim Summary" --> Plain-Text Clipboard
          |-- "Print" --> Isolated @media print Claim Card
          +-- "Export JSON" / Two-Tap "Delete item" '''

3 Built-In Examples & Explanations:
On first load, BillSplit Shield seeds three relative-dated items so statuses remain accurate whenever you open the app:

1. SoundPeak AeroPods Pro (SP-AP3-8F42-KX71) — Status: SAFE
Setup: Purchased ~8 months ago under a 12-month warranty.
Why it's here: Demonstrates an active item with healthy remaining coverage, a green SAFE pill, and an emerald progress bar.

2. Lenovo Laptop Battery (LN-BT4-2210-RD09) — Status: DUE SOON
Setup: Purchased ~11 months ago under a 12-month warranty (≤ 30 days remaining).  
Why it's here: Demonstrates urgency sorting (pinned at the top), the amber DUE SOON badge with its subtle pulse dot, and why checking the vault early prevents paying for a replacement battery out of pocket.   

3. HomeCraft TurboMix Blender (HC-TM750-556120) — Status: EXPIRED
Setup: Warranty ended ~2 months ago.   
Why it's here: Demonstrates how expired items stay archived at the bottom with a rose EXPIRED pill—useful for serial-number lookup during paid repairs or insurance claims.   

Case Studies:   

Case Study 1: Preventing an Out-of-Pocket Laptop Battery ReplacementSituation: A college student's laptop battery begins holding less than 40 minutes of charge during exam season.   
Problem: The purchase was made nearly a year ago, the paper receipt faded in a desk drawer, and the student isn't sure whether the 12-month warranty is still active.   
BillSplit Shield Solution: Opening the vault immediately surfaces the battery under Due Soon (30d) with its serial number (LN-BT4-2210-RD09), purchase store, and remaining days. The student clicks Copy Claim Summary, checks off the 3-step service-center checklist (back up data, bring bill/box, request job sheet), prints the isolated claim card, and claims a free warranty replacement before the deadline passes.   

Case Study 2: Lightweight Asset Tracking for a 3-Person Freelance Studio   
Situation: A small design/dev team shares monitors, microphones, audio interfaces, and routers without wanting to pay monthly SaaS fees for IT asset software.
Problem: When a piece of gear fails mid-project, nobody remembers which store it came from or whether the return/warranty window is still open.   
BillSplit Shield Solution: One member logs every purchase in BillSplit Shield, uses Export All (JSON) once a month to save a backup to a shared folder, and teammates import it via Import JSON. Because import deduplicates automatically, every team member keeps an up-to-date, offline-ready warranty record with zero recurring cost.   

Architecture & Structure:

billsplit-shield/
├── index.html          # Complete single-file app (HTML5 + Tailwind CDN + CSS + Vanilla JS)
├── README.md           # Project documentation, flowchart, examples & case studies
├── LICENSE             # MIT License (add separately)
├── SECURITY.md         # Security model & privacy policy (add separately)
└── CONTRIBUTING.md     # Contribution guidelines (add separately)

Technical Constraints Held:
1. Zero innerHTML: All dynamic rendering uses textContent and createElement.
2. Single External Script: Only Tailwind CSS CDN is referenced; all logic, date math, JSON download helpers, focus trapping, and clipboard fallbacks are pure vanilla JS.   
3. Offline Backdrop Fallback: The hero Unsplash desk image gracefully hides on error (onerror), falling back to a layered slate-to-emerald CSS gradient.   

Quick Start & Deployment:
1. Run Locally: Download index.html and double-click it to open in any modern browser.
2. Deploy Free on GitHub Pages:
* Go to Settings → Pages in this repository.   
* Set Source to Deploy from a branch → main → / (root) → Save.   
* Your live site deploys automatically at https://saviochackoxavier-tech.github.io/billsplit-shield/

Security & Privacy   
1. 100% Client-Side: No backend, no telemetry, no analytics cookies, and no external API calls for user data.  
2. Input Sanitization: Both form entries and imported JSON files pass through strict sanitization (file size capped at 2 MB, date validity checked, malformed entries dropped).   

License
Released under the MIT License © 2026 Savio Chacko Xavier.
