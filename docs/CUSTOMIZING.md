# Customizing the site

Everything business-specific is in **one place**: the `<script>` at the bottom of `index.html`. You don't need to touch the HTML or CSS.

## 1. Contact details & text: `CONFIG`

```js
var CONFIG = {
  town:      "Hassan, Karnataka",
  whatsapp:  "919876543210",     // country code + number, no "+" or spaces
  phone:     "+91 98765 43210",
  email:     "hello@0450garage.in",
  instagram: "0450garage",       // without @
  hours:     "Mon–Sat · 9:30 AM – 7:00 PM",
  ...
};
```

| Key | Where it appears |
|---|---|
| `town` | Hero, About, FAQ, footer |
| `whatsapp` | Every WhatsApp button and both enquiry forms |
| `phone`, `email`, `instagram`, `hours` | Footer, "call us" link, Instagram button |
| `inspection` | Tag on step 2 of "How it works" |
| `inspectionText` | Inspection card in Pricing |
| `pay1`, `pay2`, `pay3` | Payment schedule |
| `warranty` | Post-delivery support card |
| `buildTitle`, `buildStory`, `buildBefore`, `buildAfter` | Featured build section |
| `buildPhoto` | Featured build image (e.g. `"assets/images/my-classic.jpg"`) |

Search the file for `___`. Every blank must be filled before going live.

## 2. Spare parts: `PARTS`

Each part is one line:

```js
{n:"Carburettor & repair kit", c:"Engine", v:"both", a:"wholesale", d:"Jets, needles, floats, diaphragms or a complete carb."},
```

| Field | Meaning | Values |
|---|---|---|
| `n` | Part name | any text |
| `c` | Category (the filter dropdown is built from these) | any text, e.g. `Engine` |
| `v` | Vehicle type | `bike`, `car`, `both` |
| `a` | Availability badge | `local` (same/next day), `wholesale` (2–5 days), `order` (1–3 weeks), `rare` (NOS/used hunt) |
| `d` | Short description | any text |

To add a part, copy a line and edit it. To remove one, delete the line. A new category appears in the filter automatically.

## 3. Photos

1. Put images in `assets/images/` (JPG/WebP, ideally under 500 KB).
2. Set `buildPhoto: "assets/images/your-file.jpg"`.

## 4. Colours

Brand colours are CSS variables at the top of the `<style>` block:

```css
--cream:#F4E9E3;    /* main background */
--cream2:#EADCD3;   /* alternate section background */
--brown:#331C10;    /* ink, buttons, dark sections */
```

Each section's theme is set by its class: none (cream), `alt` (darker cream) or `dark` (brown with cream text). For example, `<section id="pricing" class="dark">`.

Fonts are **Bebas Neue** (headings and wordmark) and **Outfit** (text), loaded from Google Fonts.

The logo is embedded in `index.html` so the page works as a single file. Separate PNGs are in `assets/brand/`:
- `logo-dark.png`: brown emblem with a transparent background, for light backgrounds
- `logo-light.png`: cream emblem with a transparent background, for dark backgrounds
- `logo-on-cream.png`: the original emblem on cream

## 5. Sections

Each section is marked with a comment such as `<!-- ===== PRICING ===== -->`. Edit the text directly, or delete a whole `<section>` you don't need. If you delete one, also remove its link from the nav.
