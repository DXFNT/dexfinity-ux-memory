---
name: Severity Encoding bez Svetelných Semaforov
description: Farebné bary na ľavo + text badges nahrádzajú semafory — efektívnejšie na skenovaní a nevytvára "zelená = všetko OK" iluziu.
type: feedback
---

## Rule

Závažnosť problému sa kóduje cez:
1. **Farebný bar** naľavo od obsahu (`div.bar` so `background: var(--dex-orange)` alebo iné)
2. **Textový badge** s kategóriou (`badge badge-critical`, `badge badge-warning`, `badge badge-info`, `badge badge-positive`)
3. **Žiadne svetelné semafor ikonky** (nie 🔴 🟡 🟢)

## Why

Aquapond audit má nájdeš `div.finding` s `div.bar` — color-coded naľavo. Lamely3D to rozšíril s jasnejšou badge hierarchiou. Oxalis to všetko kombinuje.

- **bar high** = oranžový (`--dex-orange`) — kritické
- **bar med** = modrý (`--dex-blue`) — dôležité
- **bar low** = tyrkysový (`--dex-teal`) — možnosť

Svetelné semafory sú problém, lebo:
- Cyklop nevidí triedu zelená
- V tlači semafory mizajú
- Ľudia im neveria — prezentujú ich ako "optimistické"

## How to apply

```html
<div class="finding">
  <div class="bar med"></div>  <!-- CSS určuje farbu -->
  <div class="content">
    <h4>
      <span class="badge badge-warning">Dôležité</span>
      Názov problému
    </h4>
    <p>Popis...</p>
  </div>
</div>
```

CSS:
```css
.bar { width: 4px; height: 100%; border-radius: 4px; }
.bar.high { background: var(--dex-orange); }
.bar.med { background: var(--dex-blue); }
.bar.low { background: var(--dex-teal); }
```

**Bonus:** Farebný bar kreslí oko k problému **skôr** ako text — skenuje sa rýchlejšie.
