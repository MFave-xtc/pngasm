# 🏎️ Auto Service Manager — Toyota Mark X Edition

> A lightweight, offline-capable web app for tracking vehicle services, parts, repairs, and diagnostic codes. Built for real-world use in Papua New Guinea.

![Version](https://img.shields.io/badge/version-2.0.0-E74C3C?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Mobile%20%7C%20PWA-2ECC71?style=flat-square)
![Size](https://img.shields.io/badge/size-~30KB-F1C40F?style=flat-square)

---

## What Is This?

A single-file web application that helps you manage everything about servicing your car — built specifically around a **Toyota Mark X (GRX130)** with the **4GR-FSE 2.5L V6** engine, but expandable to any vehicle.

No server. No database. No account. No internet required after first load. Just open the file and start tracking.

---

## Screenshots

| Dashboard | Service Schedule | Parts Inventory |
|-----------|-----------------|-----------------|
| Overview stats, oil quick-ref, upcoming services | Interval tracking with OVERDUE/DUE SOON alerts | Searchable parts log with costs |

| Repair History | Diagnostics (DTC) | Vehicle Settings |
|----------------|-------------------|------------------|
| Full repair log with mechanic & cost tracking | OBD-II fault code tracking with severity | Multi-vehicle support, oil specs, rego |

> *Replace this section with actual screenshots once deployed.*

---

## Features

### 📊 Dashboard
- Total expenditure tracker (PGK currency)
- Active DTC count
- Oil quick-reference card (grade, drain capacity, filter capacity)
- Upcoming/overdue service alerts
- Recent activity feed

### 📅 Service Schedule
- 16 pre-loaded service items for the 4GR-FSE engine
- Tracks intervals by **kilometres** and **time (months)**
- Visual status: `OK` / `DUE SOON` / `OVERDUE`
- Tap any item to log it as completed
- Add custom service items
- Odometer auto-updates when you log a service

### 📦 Parts Inventory
- Log parts with name, OEM/aftermarket part number, supplier, quantity, cost
- Categorised by system (engine, brakes, cooling, etc.)
- Searchable
- Running cost total

### 🔧 Repair History
- Full repair log: description, date, odometer, mechanic/workshop, cost
- Parts used and notes fields
- Running cost total
- Odometer auto-updates

### 🔍 Diagnostics / DTC
- Log OBD-II diagnostic trouble codes (P/B/C/U systems)
- Severity levels: Info, Warning, Critical
- Status tracking: Active → Pending → Resolved
- Action taken and notes fields

### ⚙️ Vehicle Settings
- Pre-loaded with Toyota Mark X GRX130 details
- Fields: name, model, engine, year, colour, drivetrain, rego, VIN, odometer
- Oil specifications (grade, drain capacity, filter capacity)
- **Multi-vehicle support** — add and switch between vehicles
- Full data reset option

---

## Pre-loaded Vehicle Data

| Field | Value |
|-------|-------|
| Vehicle | Toyota Mark X |
| Model | GRX130 Sedan (RWD) |
| Engine | 4GR-FSE 2.5L V6 Direct Injection |
| Engine No. | 4GR-0746430 |
| Chassis/VIN | GRX130-6042716 |
| Registration | CBN 043 |
| Colour | White |
| Oil Grade (PNG) | 5W-30 / 10W-30 |
| Oil Capacity (drain) | 5.9L |
| Oil Capacity (with filter) | 6.3L |

---

## Pre-loaded Service Schedule

| # | Service Item | Interval (km) | Interval (months) | Critical |
|---|-------------|---------------|-------------------|----------|
| 1 | Engine Oil & Filter | 5,000 | 6 | ✅ |
| 2 | Air Filter Element | 20,000 | 12 | |
| 3 | Spark Plugs (6x Iridium) | 60,000 | 48 | |
| 4 | Drive Belt (Serpentine) | 80,000 | 48 | ✅ |
| 5 | Coolant Flush (Toyota Super LLC) | 40,000 | 24 | ✅ |
| 6 | Transmission Fluid (ATF WS) | 60,000 | 48 | ✅ |
| 7 | Brake Fluid | 40,000 | 24 | ✅ |
| 8 | Brake Pads — Front | 40,000 | 30 | ✅ |
| 9 | Brake Pads — Rear | 50,000 | 36 | ✅ |
| 10 | Battery Inspection/Replace | — | 36 | ✅ |
| 11 | Cabin/Pollen Filter | 15,000 | 12 | |
| 12 | Fuel Filter | 80,000 | 48 | |
| 13 | Timing Chain Inspection | 150,000 | — | ✅ |
| 14 | Tyre Rotation | 10,000 | 6 | |
| 15 | Wheel Alignment | 20,000 | 12 | |
| 16 | Power Steering Fluid | 60,000 | 36 | |

> Intervals are general guidelines. PNG heat and humidity may require shorter oil change intervals. Always consult your workshop.

---

## Getting Started

### Option 1: Just Open It
1. Download `index.html`
2. Open it in any modern browser (Chrome, Safari, Firefox, Edge)
3. That's it — the app runs entirely in your browser

### Option 2: Deploy to Netlify (Free)
1. Rename the file to `index.html`
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
3. Drag and drop the file
4. You get a live URL instantly

### Option 3: Deploy to GitHub Pages (Free)
1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Set source to `main` branch, root folder
4. Your app will be live at `https://<username>.github.io/<repo-name>`

### Option 4: Install as a Phone App (PWA)
1. Deploy using Option 2 or 3
2. Open the URL on your phone's browser
3. Tap **Share → Add to Home Screen** (iOS) or the install prompt (Android)
4. The app appears on your home screen like a native app

---

## Technical Details

| Spec | Detail |
|------|--------|
| **Type** | Single-file Progressive Web App (PWA) |
| **Size** | ~30 KB |
| **Framework** | React 18 (via CDN) |
| **Storage** | Browser localStorage |
| **Server** | None required |
| **Dependencies** | None to install |
| **Offline** | Works after first load |
| **Responsive** | Mobile-first, max-width 480px |
| **Currency** | Papua New Guinea Kina (PGK) |

### Architecture
```
index.html
├── <head>     — Meta tags, PWA manifest, CSS
├── <body>
│   └── <div id="root">
│       └── React App (vanilla JS, no JSX, no build step)
│           ├── App          — State management, routing, layout
│           ├── Dashboard    — Stats, oil ref, upcoming services, activity
│           ├── Sched        — Service schedule with interval tracking
│           ├── Parts        — Parts inventory with search
│           ├── Repairs      — Repair history log
│           ├── Diag         — DTC / diagnostic code tracker
│           ├── VehSet       — Vehicle settings, multi-vehicle
│           └── Modal        — Dynamic form modal (used by all modules)
└── localStorage  — All data persisted as JSON
```

### Data Structure
```json
{
  "v": "2.0.0",
  "vehicles": [{ "id": "v1", "name": "Toyota Mark X", ... }],
  "av": "v1",
  "svcItems": [{ "id": "s1", "name": "Engine Oil & Filter", "ik": 5000, "im": 6, ... }],
  "svcHist": [{ "id": "...", "sid": "s1", "vid": "v1", "date": "2025-01-15", "odo": 85000 }],
  "parts": [{ "id": "...", "vid": "v1", "name": "Oil Filter", "pn": "04152-31090", ... }],
  "repairs": [{ "id": "...", "vid": "v1", "desc": "Alternator replacement", ... }],
  "diag": [{ "id": "...", "vid": "v1", "code": "P0301", "st": "active", ... }]
}
```

---

## Data & Privacy

- **All data stays on your device.** Nothing is sent to any server.
- Data is stored in your browser's `localStorage`.
- Clearing browser data will erase the app data.

### Backup & Restore

The app includes built-in export/import functionality (found in **Vehicle Settings → Data Backup**):

**Export:**
- Tap **📤 Export Backup (JSON)** to download a timestamped backup file
- File is named `autosvc_backup_<vehicle>_<date>.json`
- Contains all vehicles, service history, parts, repairs, and diagnostic codes
- Keep backups on your phone, Google Drive, USB, or email them to yourself

**Import:**
- Tap **📥 Import Backup (JSON)** to restore from a backup file
- The app validates the file structure before importing
- Shows a summary of what will be imported (vehicles, records, parts, etc.)
- Confirms before overwriting — you won't lose data by accident

**Backup file format:**
```json
{
  "_meta": {
    "app": "Auto Service Manager",
    "version": "2.0.0",
    "exported": "2025-09-13T10:30:00.000Z",
    "vehicle": "Toyota Mark X 2004"
  },
  "data": { ... }
}
```

---

## Customising for Your Vehicle

This app ships pre-configured for a Toyota Mark X 4GR-FSE, but you can adapt it to any car:

1. **Change default vehicle data** — edit the `DEF_VEH` object near the top of the file
2. **Change service intervals** — edit the `DEF_SVC` array
3. **Add categories** — edit the `CATS` object
4. **Change currency** — search for the `fk` function and change `"K "` to your currency symbol

---

## PNG Context

This app was designed with Papua New Guinea driving conditions in mind:

- **Currency** in PGK (Kina)
- **Oil grade recommendations** adjusted for tropical heat and humidity
- **Service intervals** consider PNG road conditions and dust exposure
- **Supplier tracking** useful for logging purchases from local shops (DKS Automotive, Motorist Mart, etc.)
- **Workshop tracking** to keep a record of which mechanic did what work

---

## Roadmap

- [x] Data export/import (JSON backup & restore)
- [ ] Photo attachments for receipts and repairs
- [ ] Cost-per-km analytics
- [ ] Service reminder notifications
- [ ] Print-friendly service history report
- [ ] Dark/light theme toggle

---

## Contributing

This is a personal project, but if you find it useful and want to improve it:

1. Fork the repo
2. Make your changes
3. Submit a pull request

---

## License

MIT License — free to use, modify, and distribute.

---

## Acknowledgements

Built with care in Port Moresby, Papua New Guinea. 🇵🇬

Powered by [React](https://react.dev). No build tools harmed in the making of this app.
