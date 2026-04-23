---
name: Copy-to-Clipboard Button pre IBAN a Citlivé Údaje
description: Namiesto "vyber a kopíruj" je tlačidlo, ktoré kopíruje IBAN do clipboard — jednoduchšie, menej chýb, micro-feedback (text zmení na "OK!").
type: feedback
---

## Rule

Keď je potrebný IBAN alebo iné kopírovateľné údaje (SWIFT, reference, číslo objednávky):
1. Zobraz údaj ako text (nie v input poli)
2. Vedľa neho buď **Kop.** alebo **Copy** tlačidlo
3. Kliknutie na tlačidlo: `navigator.clipboard.writeText(value)`
4. Tlačidlo zmení text na **OK!** na 1,5 sekundy, potom sa vráti na **Kop.**

## Why

Lamely3D a Oxalis majú flip-card payment back s IBAN-om. Bez copy-to-clipboard by musel user:
1. Selektovať text myšou (ťažké na mobile)
2. Kopírovať (Ctrl+C alebo menu)
3. Navigovať do svojej banky
4. Paste (Ctrl+V)
5. **Chyba**: Ak niečo zle skopíruje, platba sa stratí

S copy-to-clipboard:
- Jeden klik
- Micro-feedback (OK!) — vie že to klikov
- Bez selection errory
- Pracuje na mobile bez problémov

## How to apply

HTML:
```html
<div style="display: flex; gap: 8px; align-items: center;">
  <span>SK18 0900 0000 0050 5804 0235</span>
  <button 
    onclick="navigator.clipboard.writeText('SK1809000000005058040235'); this.textContent='OK!'; var b=this; setTimeout(function(){b.textContent='Kop.'},1500)"
    style="background: var(--dex-blue); color: white; border: none; border-radius: 4px; padding: 4px 12px; font-size: 12px; cursor: pointer; transition: background 0.2s;">
    Kop.
  </button>
</div>
```

Alebo ako samostatný button:
```html
<button 
  class="copy-button" 
  data-copy="SK1809000000005058040235"
  onclick="copyToClipboard(this, 'SK1809000000005058040235')">
  Kop. IBAN
</button>

<script>
function copyToClipboard(btn, value) {
  navigator.clipboard.writeText(value);
  const original = btn.textContent;
  btn.textContent = 'OK!';
  setTimeout(() => { btn.textContent = original; }, 1500);
}
</script>
```

CSS (optional, pre lepší UX):
```css
.copy-button {
  background: var(--dex-blue);
  color: white;
  border: none;
  border-radius: 4px;
  padding: 6px 14px;
  font-size: 12px;
  cursor: pointer;
  transition: background 0.2s, transform 0.1s;
  font-weight: 600;
  font-family: var(--font-secondary);
}

.copy-button:hover {
  background: #0052cc;
}

.copy-button:active {
  transform: scale(0.95);
}
```

**Výsledok:** Nula errory pri kopírovaní, menej support otázok, lepší micro-interaction.
