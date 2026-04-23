---
name: Katalóg UX Komponent Decisions
description: Štruktúrovaný katalóg rozhodnutí o komponentoch naprieč 3 audit stránkami — ako sú komponenty postavené, aké CSS classes sú v pohybe.
type: reference
---

## Hero Section

**Všetkých 3 verziach (Aquapond, Lamely3D, Oxalis) je identická:**
- `background: var(--dex-navy)`
- Padding: `80px 40px 100-120px`
- Decorative circles: 3× (`circle-1`, `circle-2`, `circle-3`) — border alebo filled, opacity 0.06–0.12
- Badge: `display: inline-block`, `background: var(--dex-blue-20)`, `border-radius: 50px`, padding 6px 18px
- h1: `font-size: 44px`, `font-weight: 400`, color white
- h1 span: `color: var(--dex-blue)` — highlight key words

**Mobile responsive:**
- Padding sa zmenší na `60px 24px 80px`
- h1 sa zmenší na ~32px
- Hero-stats flex: `flex-wrap: wrap`, `gap: 48px` → `gap: 24px` na mobile

---

## Findings Block (Severity Encoding)

**HTML struktura:**
```
<div class="finding">
  <div class="bar [high|med|low]"></div>
  <div class="content">
    <h4>
      <span class="badge badge-[critical|warning|info|positive]">Label</span>
      Problem name
    </h4>
    <p>Description</p>
    <div class="rec"><strong>Odpor:</strong> Recommendation text</div>
  </div>
</div>
```

**CSS:**
- `.bar` — `width: 4px`, `height: 100%`, `border-radius: 4px`, positioned absolutely left
- `.bar.high` — `background: var(--dex-orange)` (kritické)
- `.bar.med` — `background: var(--dex-blue)` (dôležité)
- `.bar.low` — `background: var(--dex-teal)` (možnosť)
- `.content` — `padding-left: 20px`, `flex: 1`
- Badge — `display: inline-block`, `padding: 4px 12px`, `border-radius: 4px`, `font-size: 11px`, `font-weight: 600`, `margin-right: 8px`

---

## Metrics Grid

**Všetky 3 stránky majú:**
```html
<div class="metrics-grid">
  <div class="metric-card">
    <h3>Label</h3>
    <div class="value">12.5</div>
    <div class="desc">Description · Unit</div>
  </div>
</div>
```

**CSS:**
- `.metrics-grid` — `display: grid`, `grid-template-columns: repeat(auto-fill, minmax(200px, 1fr))`, `gap: 20px`
- `.metric-card` — `background: white`, `padding: 24px`, `border-radius: 12px`, `box-shadow: var(--shadow)`, `border: 1px solid var(--dex-border)`, `border-left: 4px solid var(--dex-blue)`
- `.metric-card h3` — `font-size: 14px`, `font-weight: 500`, `color: var(--dex-muted)`, `margin-bottom: 8px`
- `.metric-card .value` — `font-size: 36px`, `font-weight: 700`, `color: var(--dex-navy)`, `display: block`
- `.metric-card .desc` — `font-size: 12px`, `color: var(--dex-muted)`, `margin-top: 8px`

**Border-left color coding:**
- Default (info): `var(--dex-blue)` — modra
- Warning: `var(--dex-orange)` — oranžová (problém)
- Success: `var(--dex-teal)` — tyrkysová (pozitívum)

---

## Flip Card (Lamely3D + Oxalis evolution)

**HTML:**
```html
<div class="flip-card [featured]" id="flipCard1">
  <div class="flip-card-inner">
    <div class="flip-front">
      <!-- pricing-card content -->
    </div>
    <div class="flip-back">
      <!-- payment info -->
    </div>
  </div>
</div>
```

**CSS:**
```css
.flip-card-inner {
  transition: transform 0.6s;
  transform-style: preserve-3d;
}
.flip-front, .flip-back {
  backface-visibility: hidden;
}
.flip-back {
  transform: rotateY(180deg);
}
.flip-card.flipped .flip-card-inner {
  transform: rotateY(180deg);
}
```

**Trigger:** `onclick="document.getElementById('flipCard1').classList.toggle('flipped')"`

---

## Locked Section (Oxalis only)

**HTML:**
```html
<div class="locked-section">
  <div class="locked-content" style="opacity: 0.5; pointer-events: none;">
    <!-- content -->
  </div>
  <div class="locked-overlay">
    <div class="locked-icon"><!-- SVG lock --></div>
    <div class="locked-title">Title</div>
    <div class="locked-desc">Description</div>
    <a href="#pricing" class="locked-badge">Odomknúť →</a>
  </div>
</div>
```

**CSS:**
```css
.locked-section {
  position: relative;
  border-radius: var(--radius-lg);
  overflow: hidden;
}
.locked-overlay {
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background: rgba(0,0,0,0.6);
}
.locked-icon {
  width: 60px; height: 60px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0,101,247,0.1);
  border-radius: 50%;
  margin-bottom: 16px;
}
```

---

## Sticky Navigation

**Všetky 3:**
```css
.nav {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(255,255,255,0.96);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--dex-border);
  padding: 10px 0;
}
```

**Mobile hamburger (display: none na desktop):**
```css
.hamburger {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  padding: 8px;
  z-index: 1000;
}
.hamburger span {
  display: block;
  width: 22px;
  height: 2px;
  background: var(--dex-navy);
  margin: 5px 0;
  transition: transform 0.3s, opacity 0.3s;
}
.hamburger.active span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
.hamburger.active span:nth-child(2) { opacity: 0; }
.hamburger.active span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }
```

---

## Color Palette (consistent naprieč all 3)

```css
:root {
  --dex-blue: #0065F7;          /* primary action */
  --dex-navy: #05024E;          /* dark hero */
  --dex-white: #ffffff;         /* backgrounds */
  --dex-light-bg: #F4F6FC;      /* section background */
  --dex-blue-light: #E8F0FE;    /* soft background */
  --dex-orange: #ff7f00;        /* warning/critical */
  --dex-teal: #16AB8B;          /* success/positive */
  --dex-text: #1A1A2E;          /* body text */
  --dex-muted: #6B7280;         /* secondary text */
  --dex-border: #E5E7EB;        /* borders */
}
```

---

## Typography

- **Headlines (h1, h2, h3):** `font-family: 'Questrial', Arial, sans-serif`
- **Body (p, li, span):** `font-family: 'Poppins', Arial, sans-serif`
- **Font weights:** 300 (light), 400 (regular), 500 (medium), 600 (semi-bold), 700 (bold)
- **Line height:** `line-height: 1.6` (body), `1.15` (headlines)

---

## Spacing System

- `--radius-sm: 6px`
- `--radius-md: 12px`
- `--radius-lg: 20px`
- Section padding: `56px 0`
- Container max-width: `1100px`
- Container padding: `0 24px`
