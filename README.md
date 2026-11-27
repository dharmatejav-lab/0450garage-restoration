# 0450 Garage · Restoration & Spare Parts

A landing website for **0450 Garage Restoration**, a vehicle restoration and spare-parts sourcing service in my hometown.

> **About the name:** 0450 Garage started in 2021 as a page about my own cars and bikes. I name every vehicle, and most of them carry the **0450** registration number.

This is one project in the **0450 Garage** family. Later, all the projects will be linked from a single main 0450 Garage site.

---

## The business idea

Classic car and bike restoration, done in my hometown:

1. **A lead comes in** through WhatsApp or the enquiry form.
2. **On-site inspection:** we go to the vehicle, inspect it and give an itemised quote.
3. **Approval:** no work starts until the customer agrees to the quote.
4. **Local restoration:** trusted local mechanics and paint booths do the work. We source the parts and supervise each stage.
5. **Handover:** the customer collects the vehicle from the workshop and pays us for parts sourcing and mod help.

Parts are sourced from local shops, wholesalers, dismantlers and owner networks.

---

## Features

| Section | What it does |
|---|---|
| Hero & About | The 0450 story, with quick calls to action |
| How it works | The 5-step lead → inspection → quote → restoration → handover flow |
| Services | Full restoration, engine, body & paint, electricals, upholstery, mods, pre-purchase inspection, paperwork guidance, parts-only |
| Vehicles | Motorcycles, scooters/mopeds and cars covered |
| Featured build | A showcase of our own restored classic (photo and story are set in the config) |
| **Spare parts catalogue** | 41 common parts with search, category and bike/car filters, and availability badges (Local / Wholesale / On order / Rare hunt) |
| Restoration levels | Revive · Refresh · Full Restore · Custom Build, with typical timelines |
| Pricing | Transparent three-part quote (parts at cost + labour + 0450 fee) and a payment schedule |
| Promise & FAQ | Customer guarantees and common questions |
| **Enquiry forms** | Restoration and spare-part forms that open **WhatsApp** with the details already typed in. No backend needed |

**Brand:** the official 0450 Garage identity, with the line-art classic car emblem, cream `#F4E9E3` and espresso brown `#331C10`, **Bebas Neue** for headings and **Outfit** for body text. The logo files are in [`assets/brand/`](assets/brand).

**Tech:** a single self-contained `index.html` written in plain HTML, CSS and JavaScript. It has **no build step and no dependencies**. All styles are scoped under `.g450`, so the page can be embedded in another site without CSS clashes.

---

## Project structure

```
0450garage-restoration/
├── index.html            # The entire website (HTML + scoped CSS + JS)
├── assets/
│   ├── brand/            # Logo emblem: dark, light (transparent) & on-cream PNGs
│   └── images/           # Put build photos here (e.g. my-classic.jpg)
├── docs/
│   ├── CUSTOMIZING.md    # How to edit contact details, parts, pricing, photos
│   └── INTEGRATION.md    # How to merge this into the main 0450 Garage site
├── package.json          # Optional: `npm start` local server
├── .gitignore
└── README.md
```

---

## Run it locally

### Prerequisites
- [Git](https://git-scm.com/downloads)
- **One** of these: Node.js 18+ (for `npm start`), **or** Python 3 (built into macOS). You can also just use a browser.

### 1. Clone the repo
```bash
git clone https://github.com/<your-username>/0450garage-restoration.git
cd 0450garage-restoration
```

### 2. Start a local server (pick one)

**Option A: Node.js**
```bash
npm start
```
Then open **http://localhost:3000**

**Option B: Python (no install needed on macOS)**
```bash
python3 -m http.server 3000
```
Then open **http://localhost:3000**

**Option C: No server**

Double-click `index.html`, or run:
```bash
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

> A local server (Option A or B) is recommended, so that images in `assets/` load the same way they will once the site is live.

### 3. Test on your phone (same Wi-Fi)
Run Option A or B, find your laptop's IP address (`ipconfig getifaddr en0` on macOS), and open `http://<that-ip>:3000` on your phone.

---

## Configure before going live

Open `index.html`, scroll to the `CONFIG` block near the bottom and fill in:

- [ ] `town`: your hometown
- [x] `whatsapp`, `phone`, `email`, `instagram`: set from the brand card (+91 94941 44921 · 0450garage@gmail.com · @0450garage)
- [ ] `hours`: your working hours
- [ ] `inspection`, `inspectionText`: the inspection fee (replace `₹___`)
- [ ] `pay1`, `pay2`: the advance and stage payment percentages
- [ ] `warranty`: the support period in days/km
- [ ] `buildTitle`, `buildStory`, `buildPhoto`: your restored bike
- [ ] `PARTS`: check each availability label against your local suppliers

Full guide: [`docs/CUSTOMIZING.md`](docs/CUSTOMIZING.md)

---

## Deploy (free)

**GitHub Pages:** go to the repo's **Settings → Pages → Source: Deploy from branch → `main` / root**. The site will be live at `https://<your-username>.github.io/0450garage-restoration/`.

Netlify, Vercel or Cloudflare Pages also work. Point them at the repo with no build command, and use `/` as the publish directory.

---

## Roadmap

- [ ] Fill in real contact details and pricing
- [ ] Add before/after photos of the first customer builds
- [ ] Add real testimonials once jobs are delivered
- [ ] Merge into the main **0450 Garage** site ([`docs/INTEGRATION.md`](docs/INTEGRATION.md))
- [ ] Optional: send leads to a Google Sheet as well as WhatsApp

---

## Contact

**Dharma Teja Vinnakota**, Founder · 0450 Garage
📞 +91 94941 44921 · ✉️ 0450garage@gmail.com · 📷 [@0450garage](https://instagram.com/0450garage)

© 0450 Garage. All rights reserved.
