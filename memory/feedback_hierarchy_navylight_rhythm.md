---
name: Navy–Light Rhythm pre Information Hierarchy
description: Striedajúce si tmavé (navy) a svetlé sekcie budujú čitateľský rytmus a znižujú vizuálnu únavu pri dlhom čítaní.
type: feedback
---

## Rule

Sekcie sa musia striedať medzi `background: var(--dex-navy)` (tmavá, zvyčajne hero alebo urgency) a `background: var(--dex-light-bg)` (svetlá, zvyčajne content sekcie). Táto alterácia vytvára prirodzený "breather" efekt a zvýrazňuje hranice medzi logickými blokmi.

## Why

V audite Aquapond (baseline 21.4.) sa toto vidí jasne:
- **Hero (navy)** — stanoví autoritu a tón
- **Urgency bar (blue)** — CTA na pohľad
- **Meta findings (light)** — čítateľný obsah
- **Social proof (alt light)** — ďalší obsah
- **PageSpeed metrics (light)** — analýza
- **Competition (alt light)** — tabuľka

Bez tejto alterácie by stránka bola monotónna. Oko niet kde oddýchnuť.

## How to apply

1. V CSS: Definuj `section.alt { background: var(--dex-light-bg); }`
2. V HTML: Striedaj `<section>` s `<section class="alt">` — minimálne každé 2–3 sekcie
3. Testuj na mobile — navy a light musia mať dosť contrstu v headline fontoch
4. Padding: Sekcie majú `padding: 56px 0` — jednotný spacing naprieč all versions

**Výsledok:** Čitateľ vidí jasné "bloky" informácie bez toho, aby sa musel orientovať v tmavomodrom pekle.
