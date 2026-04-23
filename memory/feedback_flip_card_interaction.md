---
name: Flip Card Pattern pre Pricing & Payment Info
description: Flip card interakcia ukrýva citlivé údaje (IBAN, suma) sa zadnou stranou klikateľného kartičky — znižuje vizuálny chaos a keď je potrebný IBAN, je na frontside ukryť.
type: feedback
---

## Rule

Cena karty majú dve strany:
- **Front:** Ponuka, cena, features, CTA tlačidlo
- **Back:** Platobné údaje (IBAN, suma, banka, VS), info o postupe

Kliknutie na CTA otočí kartu. Druhé kliknutie ju otočí späť.

## Why

Lamely3D (18.4.) to prvýkrát predstavil — videl som to v `flip-card` classe. Oxalis to vzal a rozšíril.

**Problémy bez flip cardu:**
- IBAN je viditeľný všetkým (security theater, ale zákazníci to vidí)
- Karta je na výšku 2x dlhšia (cognitive overload)
- CTA button je malý — musel by byť pod IBAN

**S flip cardom:**
- Informácie sú segregované
- UI zostáva čisté — FrontEnd = ponuka, BackEnd = transakcia
- Micro-interaction robí viac **engaging** (ľudí to bavú)
- Copy-to-clipboard button na back je prirodzený

## How to apply

HTML:
```html
<div class="flip-card" id="flipCard1">
  <div class="flip-card-inner">
    <!-- FRONT SIDE -->
    <div class="flip-front">
      <div class="pricing-card">
        <h3>Produkt</h3>
        <div class="price">1 290€</div>
        <ul class="features">...</ul>
        <button class="pricing-cta" onclick="document.getElementById('flipCard1').classList.toggle('flipped')">
          Objednať → Zobraziť platobné údaje
        </button>
      </div>
    </div>
    <!-- BACK SIDE -->
    <div class="flip-back">
      <div style="font-size: 28px; font-weight: 700; color: white;">1 290€</div>
      <table>
        <tr>
          <td>IBAN</td>
          <td>SK18 0900... 
            <button onclick="navigator.clipboard.writeText('SK1809...')">Kop.</button>
          </td>
        </tr>
      </table>
      <button class="pricing-cta" onclick="document.getElementById('flipCard1').classList.toggle('flipped')">
        ← Späť
      </button>
    </div>
  </div>
</div>
```

CSS:
```css
.flip-card-inner {
  transition: transform 0.6s;
  transform-style: preserve-3d;
}
.flip-card.flipped .flip-card-inner {
  transform: rotateY(180deg);
}
.flip-front, .flip-back {
  backface-visibility: hidden;
}
.flip-back {
  transform: rotateY(180deg);
}
```

**Výsledok:** Čisté, intuitívne, a bezpečnejšie vyzerajúce platby.
