# 🏎️ Auto Service Manager — Toyota Mark X Edition

> A lightweight, offline-capable web app for tracking vehicle services, parts, repairs, and diagnostic codes. Built for real-world use in Papua New Guinea.

![Version](https://img.shields.io/badge/version-3.0.0-E74C3C?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Mobile%20%7C%20PWA-2ECC71?style=flat-square)
![Size](https://img.shields.io/badge/size-~47KB-F1C40F?style=flat-square)

---

## What Is This?

A single-file web application that helps you manage everything about servicing your car — built specifically around a **Toyota Mark X (GRX130)** with the **4GR-FSE 2.5L V6** engine, but expandable to any vehicle.

No server. No database. No account. No internet required after first load. Just open the file and start tracking.

---

## What's new in v3.0.0

**Corrected vehicle record.** The model year was previously recorded as 2004. The GRX130 is the second-generation Mark X, launched late 2009, so the year is now `2010 (est)` pending confirmation from an auction sheet or build plate. The odometer is seeded at 73,452 km.

**Acquisition baseline.** The car was bought from Destiny Motors Ltd on 11 August 2025 at 14,000 km, having been imported via MV Kyowa Orchid and released from Motukea on 30 July 2025. Recording that baseline lets the app separate the vehicle's light Japanese life from its working life in Port Moresby.

**Duty-cycle awareness.** From the acquisition baseline the app now derives a real km-per-month rate — currently around 4,850 km/month, or 159 km/day. Every service item with a distance interval gets a projected due date from that rate, so the schedule warns on distance rather than on the calendar. This matters: at this rate every kilometre threshold lands long before its month equivalent, and a purely time-based schedule would show items as fine when they are already well overdue.

**Tyre module.** New tab tracking each corner with brand, pattern, size, load and speed rating, DOT date code, origin and condition. The DOT code is parsed into a build week and year and an age in years. The module audits the set and flags mismatched brands, mixed speed ratings, mixed sizes, age-expired rubber, damaged tyres, winter compounds fitted in the tropics, and unassigned positions.

**Compliance card.** Registration/CTP and safety inspection expiry dates with days remaining.

**Honest "no record" state.** Items with no service history now read `NO RECORD` in grey rather than `OVERDUE` in red. Only genuinely overdue items show red, so the dashboard means something from day one.

**Non-destructive migration.** Existing saved data upgrades in place. Service history, parts, repairs and DTC logs are preserved; only missing fields are filled.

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

### 🛞 Tyres
- One record per corner: position, brand, pattern, size, load/speed rating, origin
- DOT date code parsed to build week, year, and age in years
- Condition tracking: in service / damaged / spare / retired
- Automatic set audit — mismatched brands, mixed speed ratings, mixed sizes, age-expired rubber, damaged tyres, winter compound in tropical use, unconfirmed positions
- Danger-level flags surface on the dashboard

### ⚙️ Vehicle Settings
- Pre-loaded with Toyota Mark X GRX130 details
- Acquisition date and odometer baseline, driving the duty-cycle calculation
- Registration and safety inspection expiry dates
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
| Acquired | 11 Aug 2025 @ 14,000 km (Destiny Motors Ltd) |
| Current odometer | 73,452 km |
| Duty cycle | ~4,850 km/month |
| Registration | CBN 043 (CTP expires 02 Aug 2027) |
| Colour | White |
| Oil Grade (PNG) | 5W-30 / 10W-30 |
| Oil Capacity (drain) | 5.9L |
| Oil Capacity (with filter) | 6.3L |

---

## Tyres As Fitted

Verified from sidewall photographs on 19 August 2026.

| Qty | Brand / Pattern | Size | Rating | DOT | Age | Note |
|-----|-----------------|------|--------|-----|-----|------|
| 3 | Bridgestone Blizzak VRX2 | 215/60R16 | 95Q | 4219 | ~6.9 yrs | Studless winter, made in Japan. One shows shoulder chunking and tread/sidewall separation. |
| 1 | Joyroad | 215/60R16 | 95V | 0825 | ~1.5 yrs | Different brand, compound and speed rating to the other three. |

Three findings worth acting on. The set is mismatched across brand, compound and speed rating, which means the axles behave differently under braking and in the wet. The Blizzaks are approaching seven years old, and a studless winter compound in Port Moresby heat ages faster than that figure suggests — the chunking on one of them is the compound failing, not tread wear. And the whole car is limited by its lowest speed rating, which is the Q at 160 km/h.

Replacement target: 215/60R16, **H or V rated**, summer or all-season pattern, all four together.

**Reading a DOT code:** the last four digits of the DOT stamp are the build date. `4219` means week 42 of 2019. Inspect from five years, replace by ten regardless of tread depth.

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

### What those intervals mean at ~4,850 km/month

The kilometre intervals above are correct manufacturer figures. The *month* figures are the ones that mislead on a car working this hard, because every distance threshold arrives long before its calendar equivalent. Real cadence:

| Item | Interval | Real cadence at current rate |
|------|----------|------------------------------|
| Engine oil & filter | 5,000 km | **~every 31 days** |
| Cabin/pollen filter | 15,000 km | ~every 3 months |
| Air filter | 20,000 km | ~every 4 months |
| Tyre rotation | 10,000 km | ~every 2 months |
| Wheel alignment | 20,000 km | ~every 4 months |
| Brake fluid | 40,000 km | ~every 8 months |
| Coolant flush | 40,000 km | ~every 8 months |
| Brake pads — front | 40,000 km | ~every 8 months |
| Brake pads — rear | 50,000 km | ~every 10 months |
| Transmission fluid | 60,000 km | ~every 12 months |
| Spark plugs | 60,000 km | ~every 12 months |

The app computes these live from the odometer and acquisition baseline, so the projections stay accurate as the driving rate changes.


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
