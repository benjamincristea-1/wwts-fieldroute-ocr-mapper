# wwts-fieldroute-ocr-mapper
🗺️ Geospatial dispatch mapper, OCR screenshot parser & FedEx parts route optimizer designed for WWTS Field Service Technicians. Architected from handwritten wireframes; code built with Machine Learning AI (Google Gemini).

# 🗺️ WWTS FieldRoute OCR: Automated Work Order Mapper, FedEx Hub Tracker & Mileage Engine

An interactive geospatial dispatch and route-planning web application designed for **Field Service Engineers and Dynamic Server Support Technicians at Worldwide TechServices (WWTS)**.

**WWTS FieldRoute OCR** transforms daily hardware repair dispatches by extracting structured work order data directly from mobile screenshots, color-coordinating FedEx part pickups (**Hillside** vs. **Downtown Chicago**), automatically detecting multiple work orders inside the **same building on different floors**, tracking part pickup status and scheduled day-dimming, and calculating real-time **Estimated Drive Times**, road mileage, and **$0.40/mile reimbursement payouts**.

> 🤖 **AI Engineering Attribution:** Product requirements, field-service workflow architecture, and handwritten UI/UX wireframes were designed by the author; application code was built and iteratively engineered with AI assistance.

---

## 🆕 What's New in Version 2.0

### 📱 Multi-Screenshot & Multi-Work-Order OCR
* **Batch Multiple Screenshots at Once:** Upload, drag-and-drop, or `Ctrl+V` paste multiple WWTS dispatch screenshots simultaneously with a live per-image OCR progress bar.
* **Single-Screenshot Multi-Work-Order Splitting:** Automatically detects when a single WWTS list screenshot contains multiple `WA#` cards and plots each work order as its own independent pin and address.
* **20-Second Upload Summary Pop-Up:** Displays clickable Last-4 badges, addresses, and a 20-second visual countdown bar after every upload so you can jump straight to any new point.
* **More Accurate `WA#` & Address Scanning:** Improved OCR character normalization (`WAIIQ`/`WAIIS` → `WA1119`, leading list artifact cleanup, Midwest US state validation, UI button noise filtering like `Contact Customer` / `Put yourself onsite`, and geographic coordinate bounds checks).
* **Duplicate Work Order Alert (`⚠️` Toast):** When scanning screenshots, if a `WA#` work order already exists on the map, it skips duplicating it and pops up a **`Duplicate Work Order Detected`** warning with **`Dismiss`** and **`View Existing`** buttons.

### 📦 Faster FedEx Workflow & Part Pickup Tracking
* **"All Points" Inline FedEx Shortcuts:** Type the **4-digit FedEx Pkg#** and toggle **🟢 Hillside** or **🟡 Chicago** directly inside the **All Points** drawer without opening each point's detail form one by one.
* **Picked-Up Status Toggle:** Mark each work order's FedEx part as **`✅ Picked Up`** or **`❌ Not Picked Up`** directly from the All Points drawer or detail modal, showing a `📦✅` badge on the map pin once picked up.

### 📅 Added-Day Badges, Schedule Clock & Progressive "Dark Room" Dimming
* **Top-Left Day-Added Badge with Ordinals *(12-15-2026)*:** Displays the day of the month each work order was added right in its top-left corner with proper ordinal endings (e.g., `4th`, `9th`, `10th`, `15th`, `21st`, `3rd`), preserved even when points are edited.
* **Manual Day Planning + Mini Clock Badge *(12-15-2026)*:** Optionally pick a specific target day inside a work order's modal to show a mini clock icon with the weekday and ordinal day next to the added day (e.g., `F 18th` for Friday the 18th, `TH 17th` for Thursday the 17th). Stays off unless you manually select a day, and can be cleared in 1 click.
* **Progressive Future-Day Dark Glow *(12-15-2026)*:** When a manually selected day is in the future, the entire work order point — pill, border, pointer arrow, last-4 digits, FedEx package number, corner badges, and route line — dims with a subtle dark glow (`subtleDarkGlowPulse`) that scales from super dark on faraway dates to lighter-dark each day closer, returning to full bright on Today.

### 🧭 Route Optimization, Map Decluttering & Responsive Polish
* **Radial Default + Furthest-to-Closest Sequential Run:** Route Overview starts in **Radial** mode (auto-enabled when work orders are present) and switches in 1 click (`🔄 Mode: Radial / Sequential`) to a **Furthest → Closest** sequential driving run with same-building bundling.
* **1-Click Multi-Stop Google Maps & Printable Manifest:** Send up to 9 sequenced stops straight to turn-by-turn **Google Maps** navigation (`🚀 Google Maps`) or print a clean daily clipboard manifest (`🖨️`).
* **Compact Pins Toggle (`📌 Pins: Full / Compact`):** Switch between full pin details and compact 4-digit WO# pins that expand on hover.
* **Zoom-Out Pin Tethers:** Automatically nudges crowded/same-building pins apart and draws a thin black dashed tether line and anchor dot pointing to each pin's true street location.
* **New Basemap Color Options & Collapsible Desktop Color Key:** Added **`🗺️ Google (Clean Muted)`**, **`⬜ Clean Light Gray`**, and **`🌑 Clean Dark Dispatch`** alongside Google Maps, Esri Street, and Satellite, plus a collapsible **`🎨 Color Key`** button on both desktop and mobile.
* **Responsive Viewport Alignment & Clean Slate Reliability:** Dynamic `ResizeObserver` layout keeps bars, toasts, and pop-ups aligned to any browser size; starts with a clean slate (`Home Base` only) with **`📥 Demo`** and **`🗑️ Clear`** controls; adds screenshot compression, `localStorage` quota recovery, and geocoding cache.

---

## 🎯 Project Purpose & Real-World Field Problem

Field Server Support Technicians managing high-volume enterprise hardware dispatches (Dell, Lenovo, HP servers, desktops, and laptops) must coordinate multiple moving parts under strict Service Level Agreements (SLAs):
1. **Fragmented Dispatch Portals:** Copying addresses, `WA#` work order numbers, site codes, and contact info from mobile dispatch screenshots into standard map apps one by one wastes valuable morning prep time.
2. **Multi-Floor Downtown High-Rises:** In dense areas like Downtown Chicago, a technician may have **2 or more work orders inside the exact same building on different floors** (e.g., Willis Tower 44th Floor and 71st Floor). Standard maps stack pins on top of each other, hiding the second ticket.
3. **FedEx Parts Turnaround:** Technicians must pick up replacement parts from specific FedEx Ship Centers (**Hillside** `300 Craig Pl` or **Downtown** `1242 S Canal St`) and match the **last 4 digits of the FedEx package number** to the corresponding work order.
4. **Mileage Reimbursement & 45-Mile Rule:** Technicians are reimbursed at **$0.40/mile** from drop locations to consecutive work orders, and qualify for home-base mileage reimbursement when a first or last leg exceeds **45 miles from Home Base**.

**WWTS FieldRoute OCR** solves all four problems in a persistent, zero-backend browser interface.

---

## ✏️ From Handwritten Wireframes to Production App

This project was engineered from the ground up starting with paper product specifications and low-fidelity UI wireframes:

* **Stage 1 — Functional Spec (`Interactive Map Purpose & List`):** Defined persistent map pins, color-coded stop categories, click-for-details drawer, two-point mileage calculation, and the "Auto-Fed" screenshot ingestion button.
* **Stage 2 — UI Wireframe (`Prototype`):** Sketched the Chicagoland map view, `[Points]` pop-out sidebar, `[Add Point]` screenshot/manual modal, and the 12-field work order detail and technician notes form.
* **Stage 3 — Iterative Engineering (`index.html` v1 → v2.0):** Built and refined the live single-file app with live OSRM road routing, multi-WO client-side OCR, inline FedEx hub/pickup workflows, multi-floor building glow detection, day-added & scheduled dark-glow indicators, and responsive pin/badge decluttering.

---

## ✨ Core Feature Set

### 1. 📍 Persistent Pill Pins & Smart Color-Coding Taxonomy
Every pin displays the **last 4 digits of the `WA#` work order number** (and optional `📦 Last 4 FedEx Pkg #` / `📦✅` pickup indicator):
* 🔴 **Red (`🏠 HOME`):** Default Home Base centered in **North Lawndale (`3600 W 16th St, Chicago, IL 60623`)**, accessible via **`🏠 Enter Home Base`**.
* 🟠 **Orange (`📦 HILL` / `📦 DTWN`):** Dedicated FedEx Parts Pickup / Drop locations.
* 🟢 **Blue-to-Green Gradient Pin:** Work order with parts assigned to the **Hillside FedEx Hub**.
* 🟡 **Blue-to-Light-Yellow Gradient Pin:** Work order with parts assigned to the **Downtown Chicago FedEx Hub**.
* 🟣 **Animated Purple Gradient Glow (`🏢`):** Automatically triggers when **2 or more work orders share the same street address or building**, fanning pins side by side with coordinated Hillside/Chicago gradients.
* 🌑 **Subtle Dark Glow (Future Selected Day):** Dims the entire point smoothly based on how many days away a manually selected target date is.

### 2. 📦 One-Click "Fedex Pickup" Menu & Quick Inline Tracking
* **Top-Bar `📦 Fedex Pickup ▾` Dropdown:** Plot or remove **Hillside** (`300 Craig Pl, Hillside, IL 60162`) and **Chicago (Downtown)** (`1242 S Canal St, Chicago, IL 60607`) with **`+ Add Both`** and live `✅ On Map` indicators.
* **All Points Inline Bar:** Enter the 4-digit FedEx Pkg#, mark **`✅ Picked Up`**, and select **🟢 Hillside** or **🟡 Chicago** right from the sidebar list.

### 3. 🌐 Color-Coded Route Overview, Sequential Run & Hover Spotlight
* **Radial & Sequential Routing:** View direct Home Base routes (**Radial**) or a **Furthest → Closest Sequential Driving Run**, ranked with color-coded lines, category filter chips (`All Stops`, `🟢 Hillside`, `🟡 Chicago`, `🟠 Pickup`, `🟣 Same Bldg`), hover spotlighting, **`🚀 Google Maps`** multi-stop export, and **`🖨️`** manifest printing.
* **2-Point Miles Mode & Auto-Alignment:** Measure road miles, drive time, and `$0.40/mi` payout between any two pins, with automatic screen-space de-overlapping and dashed black tethers when zoomed out.

### 4. 📱 Multi-Screenshot OCR Pipeline & Productivity Shortcuts
* **Drag-and-Drop / Multi-File / `Ctrl+V` Screenshot Upload:** Client-side **Tesseract.js OCR** reads single detail screenshots or splits multi-order list screenshots into separate pins, showing a 20-second upload summary toast.
* **One-Click Copy Email (`📋 Copy`), Instant Delete + Undo (`Ctrl+Z`), & Basemap Switcher:** Includes `🗺️ Google Maps`, `🗺️ Google (Clean Muted)`, `⬜ Clean Light Gray`, `🌑 Clean Dark Dispatch`, `🛣️ Esri Street`, and `🛰️ Satellite`.

---

## 🛠️ Tech Stack

* **Frontend UI:** HTML5, Tailwind CSS, Vanilla JavaScript (ES6+).
* **Geospatial Mapping & Routing:** Leaflet.js, Google/Esri Tile Layers, OSRM Driving API, ArcGIS + Photon Geocoder with local caching.
* **Optical Character Recognition (OCR):** Tesseract.js v5 (Client-Side WebAssembly OCR).
* **Persistence:** Browser `localStorage` (`wwts_points_v9` & `wwts_geocode_cache_v1`) with screenshot compression, quota recovery, and JSON Export/Import.

---

## 🚀 Quick Start

1. Clone this repository or download `index.html`, or open the live GitHub Pages site: `https://benjamincristea-1.github.io/wwts-fieldroute-ocr-mapper/`
2. Open `index.html` directly in any modern desktop or mobile browser (no build step or server installation required).
3. Click **`📦 Fedex Pickup`** to plot **Hillside** / **Chicago (Downtown)** hubs, click **`➕ Add Work Order`** to upload one or multiple WWTS screenshots (or **`📥 Demo`** in `All Points` to explore sample stops), and use **`🌐 Route Overview`** to inspect Radial or Furthest → Closest Sequential routes.
