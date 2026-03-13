# SoloTrainer Packs 💪

> Stop using Excel for your training clients.

**The simplest pack manager for independent fitness coaches.** Track client sessions, send professional PDF invoices, and never miss a renewal — all offline, no backend, no subscription.

---

## 🎯 What it does

| Feature | Description |
|---|---|
| **Client Packs** | Add clients with session packs (5, 10, 20…) and price |
| **Session Logging** | One-click session decrement with date history |
| **Renewal Alerts** | Red badge automatically when ≤2 sessions remain |
| **PDF Invoices** | Professional invoices generated client-side with html2pdf.js |
| **Dashboard** | Color-coded overview of all clients at once |
| **100% Offline** | localStorage only — no server, no account |

---

## 🚀 Quick Start

No install needed. Just open `index.html` in any browser.

```bash
git clone https://github.com/XavierKain/solotrainer-packs
cd solotrainer-packs
open index.html   # macOS
# or drag & drop index.html into Chrome/Firefox
```

---

## 📁 Files

```
solotrainer-packs/
├── index.html      # The app (everything in one file)
├── landing.html    # Marketing landing page
└── README.md
```

---

## 🛠️ Stack

- **HTML + CSS + Vanilla JS** — zero dependencies, zero build step
- **Tailwind CSS** via CDN — utility styling
- **html2pdf.js** via CDN — client-side PDF generation
- **localStorage** — persistent storage, no backend

---

## 💰 Pricing

**$7 one-time** — no subscription, no seat limits, use forever.

---

## 🎨 Design System

Built following the `ui-ux-pro-max` skill design tokens:

- **Primary color:** `#1B2B4B` (Navy)
- **Accent:** `#F4A61F` (Gold)
- **Typography:** Barlow Condensed (headings) / Barlow (body)
- **Pattern:** Social Proof-Focused landing, Hero + Testimonials + CTA
- **Accessibility:** WCAG AA compliant, `prefers-reduced-motion` respected

---

## 📸 Features breakdown

### Dashboard
- 4 stat boxes: Total Clients / Active / Needs Renewal / Sessions This Month
- Card grid with visual pack progress bars

### Client Modal
- Large session counter
- One-click "Log Session" button
- Alert banner at ≤2 sessions
- Full scrollable session history

### Invoice Generator
- Trainer name, email, invoice #, price, date, notes
- Clean PDF with session history table
- Auto-saves trainer info for next invoice

---

## 🧑‍💻 Contributing

This is intentionally a static, single-file app. Keep it that way.

If you want to extend it:
- Add `import/export JSON` for backup
- Add pack renewal history
- Add client notes / goals section

---

*Built for real PTs who want simple, not sophisticated.*
