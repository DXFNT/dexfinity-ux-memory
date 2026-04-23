---
name: Metric Cards s Border-Left Color Encoding
description: Kľúčové metriky sa renderjú ako karty s farebným ľavým okrajom — farba enkóduje status bez textu, číslo je ľahko skenovateľné.
type: feedback
---

## Rule

Každá metrika (`div.metric-card` v `div.metrics-grid`) má:
1. **Border-left: 4px** s farbou podľa statusu
2. **h3 label** — názov metriky
3. **div.value** — veľké číslo (36px, font-weight 700)
4. **div.desc** — krátky popis

Farby border-left:
- `border-left-color: var(--dex-orange)` — problém/varovanie (PageSpeed, výkon)
- `border-left-color: var(--dex-blue)` — výchozí/info (běžné metriky)
- `border-left-color: var(--dex-teal)` — pozitívum/úspech (ratings, strong base)

## Why

Aquapond má `metric-card` grid s metrikami ako "Google hodnotenie 4,7 / 5", "Spolu recenzií 554". Každá karta by bez farby bola rovnaká — monotónna.

S border-left farbou:
- Eye-tracking: Farba привлekает oko **skôr** ako čítaš text
- Quick scan: Oranžový = "daj na to pozor", modra = "info", tyrkysová = "dobré"
- Respektuje rôzne typy farieb (monochromatické videnie, typ slepos)

## How to apply

HTML:
```html
<div class="metrics-grid">
  <div class="metric-card">
    <h3>Google hodnotenie</h3>
    <div class="value">4,7 / 5</div>
    <div class="desc">86 recenzií · Google Maps</div>
  </div>

  <div class="metric-card" style="border-left-color: var(--dex-orange);">
    <h3>Performance</h3>
    <div class="value">43 / 100</div>
    <div class="desc">mobilné skóre (problém)</div>
  </div>

  <div class="metric-card" style="border-left-color: var(--dex-teal);">
    <h3>Domain Rating</h3>
    <div class="value">43</div>
    <div class="desc">silný base</div>
  </div>
</div>
```

CSS:
```css
.metrics-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 20px;
}

.metric-card {
  background: var(--dex-white);
  border-radius: var(--radius-md);
  padding: 24px;
  box-shadow: var(--shadow);
  border: 1px solid var(--dex-border);
  border-left: 4px solid var(--dex-blue);  /* default */
}

.metric-card h3 {
  font-size: 14px;
  font-weight: 500;
  color: var(--dex-muted);
  margin-bottom: 8px;
}

.metric-card .value {
  font-size: 36px;
  font-weight: 700;
  color: var(--dex-navy);
  display: block;
}

.metric-card .desc {
  font-size: 12px;
  color: var(--dex-muted);
  margin-top: 8px;
}
```

**Výsledok:** Metriky sa skenovajú podľa farby skôr ako text — rýchlejší contexto, lepšie pochopenie statusu.
