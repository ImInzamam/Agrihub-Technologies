# Agrihub Technologies — Next-Generation Global Export Platform

> **“THE FUTURE OF GLOBAL TRADE STARTS HERE.”**  
> *Connecting Industries. Empowering Businesses. Moving the World Forward.*  
> **One Group. Multiple Industries. Global Opportunities.**

---

## ✨ What's Included

1. **Futuristic Visual Identity:** Deep black, midnight navy, electric blue, neon cyan, subtle violet, and metallic silver glassmorphism with ambient aurora lighting, dynamic glowing borders, animated SVG logo, and responsive typography (`Space Grotesk`, `Inter`, `JetBrains Mono`, `Noto Sans Arabic`, `Noto Sans Malayalam`).
2. **Immersive 3D Hero Experience (`js/globe.js`):** Interactive Three.js 3D Earth centered on Kerala/India with procedural luminous continents (no CORS image failures), Fresnel atmospheric halo, orbital rings, starfield particles, glowing trade routes, animated cargo ships & aircraft, mouse-driven parallax, floating category nodes, and an automatic 2D Canvas holographic fallback.
3. **Interactive Industry Universe:** Six flagship 3D-tilt floating panels with cursor-tracked glare (`Agriculture & Food`, `Seafood & Marine`, `Coconut & Natural Products`, `Textiles & Garments`, `Industrial Materials`, `Consumer Products`), each opening a full detail modal with products, specs, standards, RFQ prefill, and pre-filled WhatsApp inquiry links.
4. **Full 14-Vertical Group Architecture:** All 14 Agrihub Technologies verticals preserved cleanly in the About section.
5. **Futuristic Product Showcase:** Category filters, horizontal scroll controls, interactive product hotspot pins, animated specifications, instant RFQ & WhatsApp spec buttons.
6. **Interactive Digital Trade Globe:** Full-width draggable 3D globe with clickable country markers, corridor telemetry panel, rotate/reset controls, and **editable destinations** (`js/data.js` or Supabase CMS — no invented export claims).
7. **Live Multilingual & Arabic RTL Engine (`js/i18n.js`):** 11 languages (`EN`, `AR` with full RTL, `ML`, `HI`, `ES`, `FR`, `DE`, `ZH`, `JA`, `PT`, `RU`) with animated modal, URL query persistence (`?lang=ar`), and `localStorage` persistence.
8. **Direct WhatsApp Enquiry Desk:** Form-free inquiry flow where all quote, product, industry, and corridor CTAs open pre-filled WhatsApp chats to **`+91 906 123 1244`** (with secondary line `+91 9995 568 766`).
9. **Floating Glass WhatsApp Button:** Subtle pulsing circular green WhatsApp button across the entire site with `"Talk to Our Export Team"` hover tooltip and product-specific pre-filled messages.
10. **Supabase CMS Ready:** Complete SQL schema in `supabase/schema.sql` and optional connector in `js/supabase-config.js`.

---

## 📂 Project Structure

```
C:\Development workshop\
├── index.html
├── server.ps1
├── README.md
├── css\
│   └── style.css
├── js\
│   ├── supabase-config.js   # Optional Supabase CMS + RFQ hook
│   ├── data.js              # Config, 6 industries, 14 verticals, products, editable destinations
│   ├── i18n.js              # 11-language translation & Arabic RTL engine
│   ├── globe.js             # Lazy-loaded Three.js 3D globes + 2D Canvas fallback
│   └── main.js              # 3D tilt, modals, hotspots, GSAP scroll choreography, live RFQ
└── supabase\
    └── schema.sql           # Ready-to-run Postgres schema + RLS policies
```

---

## 🚀 Run Locally

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\server.ps1 -Port 8080
```
Then open **`http://localhost:8080`** (or drag the folder onto [Netlify Drop](https://app.netlify.com/drop) for a public `https://` link).

> **First-time Email RFQ Setup:** Submit one test inquiry on a live `http://` or `https://` URL, then open `info.agrihubtech@gmail.com` and click the FormSubmit activation email once. All future RFQs will arrive directly in your inbox.

---

## 📍 Contact Details

- **Registered Office:** 11/267, Second floor, Kanjiram Nilkkunnathil Building, Omalloor-Kulanada Road, Ulanadu, Kerala, India - 689503
- **Mobile:** `+91 906 123 1244` / `+91 9995 568 766`
- **WhatsApp:** `+91 906 123 1244` / `+91 9995 568 766`
- **Email:** `info.agrihubtech@gmail.com`
