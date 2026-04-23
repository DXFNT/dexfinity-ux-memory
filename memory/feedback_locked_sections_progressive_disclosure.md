---
name: Locked Sections pre Progressive Disclosure Bez Modálov
description: Obsah v "locked" sekcii sa ukazuje ako deaktivovaný (opacity, overlay s ikonkou zámku) a má CTA "Odomknúť" — zvyšuje value perception bez popup modálov.
type: feedback
---

## Rule

Sekcie s hodnotným obsahom, ktoré sú dostupné len po kúpe/upgrade sa renderujú ako:
1. **Tlmený obsah** — `opacity: 0.5` alebo blur filter
2. **Overlay ikonka** — svg zámku v strede
3. **Locked-overlay div** — tmavé pozadie s tlačidlom "Odomknúť →"
4. **CTA bod do #pricing** — pri kliknutí na "Odomknúť" skoči to na pricing sekciu

## Why

Oxalis audit ich prvýkrát vidím takto systematicky — 3 locked sekcie (`#locked-section`):
1. ROAS & Výkonnostná analýza
2. Wasted Spend analýza
3. Detailný akčný plán na 90 dní

Bez toho by bolo:
- Všetko viditeľné — klient nevie čo dostáva naviac
- Žiadna FOMO — nepochopí hodnotu
- Skákavý UX — modal dialogy sú frustrujúce

S locked sekcami:
- Vidí čo obsahuje (headline + mini-desc)
- Vie že je locked (jasná ikonka)
- Vie kde to odomknúť (klik na "Odomknúť →" ide na pricing)
- Bez pop-upov — je to len CSS + smooth scroll

## How to apply

HTML:
```html
<div class="locked-section">
  <div class="locked-content" style="opacity: 0.5; pointer-events: none;">
    <h3>ROAS & Výkonnostná analýza</h3>
    <p>Detailná analýza návratnosti...</p>
    <div class="metrics-grid">...</div>
  </div>
  <div class="locked-overlay">
    <div class="locked-icon">
      <svg viewBox="0 0 24 24"><!-- lock svg --></svg>
    </div>
    <div class="locked-title">ROAS & Výkonnostná analýza</div>
    <div class="locked-desc">Detailná návratnosť reklám s benchmarks</div>
    <a href="#pricing" class="locked-badge">Odomknúť →</a>
  </div>
</div>
```

CSS:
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
  border-radius: var(--radius-lg);
}
.locked-icon {
  width: 60px; height: 60px;
  display: flex; align-items: center; justify-content: center;
  background: rgba(0,101,247,0.1);
  border-radius: 50%;
  margin-bottom: 16px;
}
```

**Výsledok:** Čitateľ vidi čo je locked, prečo to chce, a bez frustrácie.
