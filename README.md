# Dexfinity UX Memory Pack

**7 UX design learnings** extrahovaných z reálnych Dexfinity AI Ads Auditov (Aquapond, Lamely3D, Oxalis). Namiesto generických „UX principles" sú to konkrétne vzorové riešenia vyskúšané na klientských landing pages.

## Čo v tom je

### 6× Feedback (konkrétne UX patterns)

| Súbor | Čo rieši |
|---|---|
| `feedback_hierarchy_navylight_rhythm.md` | Striedanie navy/light sekcií — rytmus čítania, znížená únava |
| `feedback_severity_encoding_badges.md` | Severity cez farebné bars + badges (bez semaforov) |
| `feedback_metric_cards_border_encoding.md` | Border-left farba enkóduje status bez textu |
| `feedback_flip_card_interaction.md` | Flip card namiesto modálu pre pricing/payment |
| `feedback_locked_sections_progressive_disclosure.md` | Locked sekcie ako FOMO bez popup-ov |
| `feedback_copy_to_clipboard_iban.md` | Copy-to-clipboard mikro-interakcia |

### 1× Reference
- `reference_audit_ux_components_catalogue.md` — katalóg UX komponent decisions s CSS špecifikáciami

## Najväčšie UX insighty

1. **Farba ako primárny kódovací prvok** — border-left na metric cards, finding bars, badge systém. Oko vníma farbu rýchlejšie ako text → rýchlejšia orientácia.
2. **Progressive disclosure bez penalizácie** — locked sekcie ukážu *štruktúru* obsahu (názov + CTA), ale nie obsah. Klient vie, čo tam je, bez toho aby musel otvoriť modál.
3. **Flip cards > modály** — 3D flip na pricing kartu zobrazí IBAN údaje bez toho, aby klient opustil kontext stránky. Copy-to-clipboard priamo na zadnej strane.
4. **Mikro-interakcie budujú dôveru** — „OK!" spätná väzba pri kopírovaní IBAN, backface-visibility na flip cardoch. Signál „niekto o to dbal".
5. **Navy/light rhytm ako kognitívny odpočinok** — pri dlhých audit stránkach (2000+ riadkov HTML) striedanie pozadí dáva oku mikro-reset a drží čitateľa dlhšie na stránke.

## Evolúcia

- **Aquapond** (baseline) — zaviedla navy/light alternáciu, metric cards, severity badges
- **Lamely3D** (deep) — pridal flip-card interakciu pre pricing (3D transform namiesto modálov)
- **Oxalis** (evolution) — pridal 3× locked sekciu s progressive disclosure (FOMO bez pop-upov)

## Ako to importovať

```bash
git clone https://github.com/DXFNT/dexfinity-ux-memory.git
cd dexfinity-ux-memory
mkdir -p ~/.claude/memory
cp memory/*.md ~/.claude/memory/
```

Ak už máš `~/.claude/memory/MEMORY.md`, **NEPREPISUJ ho** — pridaj riadky z `memory/MEMORY.md` ručne.

## Súvisiace packy

- 📊 **[DXFNT/dexfinity-ai-audit-memory](https://github.com/DXFNT/dexfinity-ai-audit-memory)** — kompletný AI Ads Audit playbook (14 memory súborov)
- 🎨 **[DXFNT/dexfinity-brand-memory](https://github.com/DXFNT/dexfinity-brand-memory)** — brand foundations (farby, logá, min sizes)
- 🛠️ **[DXFNT/claude-skills](https://github.com/DXFNT/claude-skills)** — 43 Claude Code skills (install.sh pre rýchle nasadenie)

## Odkiaľ to prišlo

Tieto learnings **nie sú vymyslené** — boli extrahované analýzou reálnych audit HTML-iek (Aquapond/Lamely3D/Oxalis, všetky live pod `dxfnt.github.io`). Explore agent prešiel každú HTML, identifikoval opakujúce sa UX patterns a štrukturalizoval ich do memory formátu.

---

**Vyrobil:** Pavol Adámčik + Claude (Explore agent)
**Dátum:** 2026-04-23
**Go Beyond.** 🚀
