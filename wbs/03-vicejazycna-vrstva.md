# Fáze 3: Vícejazyčná vrstva

> Lokalizace, ne překlad. Český příběh o učitelce IVP nefunguje 1:1 v DE. Princip ale funguje — s jiným příkladem.

**Aktivní čas celkem:** ~90 min setup + recurring per piece. **Vrstva:** Build (extension Fáze 2).

> **Honest call:** Tohle není plnokrevná fáze. Je to rozšíření Claude Project z Fáze 2. Drží si svůj soubor, protože language layer + reviewer workflow má svoje vlastní úskalí. Ale neplést s milestonem — když Fáze 2 funguje, tahle vrstva se přidá za hodinu setupu.

---

## Aktivity

### A3.1 Rozšíření Claude Project o jazykovou + kulturní vrstvu

Mode: 🤝 Hybrid
Odhad: 45-60 min (vrstva 2)

Cíl: stejný case-input → 4 formáty × N jazyků. Ale ne tupý překlad.

Doplnit do Claude Project knowledge:

- 10 silných postů per cílový trh (DE, EN, SK, PL) od podobných hráčů — reference, jak lidi v tom trhu reálně píšou
- Krátký kulturní brief per trh: co rezonuje, co triggeruje odpor (1 stránka / trh)

Prompt (doplněk k A2.2):

```
Po vygenerování 4 CZ výstupů z case udělej navíc:

PRO KAŽDÝ ZE 4 FORMÁTŮ A KAŽDÝ Z CÍLOVÝCH JAZYKŮ (DE / EN / SK / PL):

1. Identifikuj, jestli core příběh funguje pro tento trh.
   - Pokud ano: lokalizuj (ne přelož). Adaptuj jména, kontext, kulturní odkazy.
   - Pokud ne: navrhni alternativní úhel se stejným principem, ale jiným příkladem.

2. Pro každou jazykovou verzi uveď:
   - VERZE (full text)
   - REVIEWER NOTES (3-5 bullets): co je rizikové, kde má native speaker dát pozor, kde jsem si jistý a kde ne.

3. SK je nejjednodušší (zachovat 90 %, jen language tweak). EN, DE, PL chtějí poctivou lokalizaci.

Nebagatelizuj. Když nějaký case není pro daný trh vhodný, řekni to a navrhni přeskočit.
```

**Deliverable:** Multi-jazyková extension Claude Projectu + per-trh cultural brief.

---

### A3.2 Reviewer workflow s native speakers

Mode: 👤 Human-led
Odhad: 30 min setup, pak ~10 min / post (recurring)

Bez native speaker review pro DE/EN/PL je tahle vrstva risk. Sám to dotáhnu jen na SK na úroveň, kterou top-tier content vyžaduje.

Checklist setupu:

- Vybrat 1 reviewer per jazyk (DE / EN / PL). Buď interně v AIbility, nebo externí freelance, nebo native v komunitě.
- Dohodnout SLA: 24-48 h turnaround na 1 post, fixní cena per kus
- Postavit lightweight workflow v Notion: draft → reviewer column → "approved" toggle → publication queue
- Šablona reviewer briefu: co kontrolovat (faktická přesnost, idiomatičnost, kulturní vhodnost, brand voice match)

Jak pomůže AI: drafting + první iterace post-review jdou přes Claude. Reviewer dostává čistý draft, ne raw překlad. Práce reviewera je 10 min, ne hodina.

**Deliverable:** Pool 3 reviewerů + workflow v Notion + SLA dohoda.

---

### A3.3 Posttiming + cultural fit research per trh

Mode: 🔍 Research
Odhad: 30 min (vrstva 1)

Než spustím první vlnu vícejazyčně, krátký research na posttiming a formát-fit per trh.

Prompt (Perplexity nebo Claude se search):

```
Pro AIbility plánuju publikovat content (LinkedIn + newsletter + blog) v jazycích CZ / SK / DE / EN / PL.

Cílovka: manažeři, podnikatelé, lektoři, učitelé — lidé, kteří profesně používají AI nebo se ji učí používat.

Najdi mi:

1. POSTTIMING per trh — kdy LinkedIn audience daného trhu nejvíc reaguje (den, hodina, time zone). Data z posledních 12 měsíců.
2. FORMÁT FIT — který formát (text-heavy / carousel / video / poll) v daném trhu performuje líp pro B2B AI obsah?
3. KULTURNÍ NUANCE — top 3 rozdíly v tom, jak se v daném trhu mluví o AI (skepse / hype / praktičnost / regulace). Cituj 2-3 zdroje per trh.
4. KOMPETICE — top 3 hráči v daném trhu, kteří už dělají podobný content. URL + 1 věta charakteristiky.

Výstup: tabulka 5 trhů × 4 osy + krátké shrnutí "kde to bude snadné / kde tvrdý chleba".
```

Co s výstupem: cultural brief per trh (input do A3.1) + plán publikace per trh (input do operačního loopu Fáze 4).

**Deliverable:** Cross-market research dokument (1 stránka per trh).

---

## Po Fázi 3 mám

- Multi-jazyční extension Claude Project (CZ / SK / DE / EN / PL)
- Reviewer pool + workflow v Notion
- Cultural brief + posttiming per trh

**Pokračuju Fází 4 → operační loop, který drží systém živý a učící se.**