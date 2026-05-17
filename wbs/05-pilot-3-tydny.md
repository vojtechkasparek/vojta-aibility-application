# Fáze 5: Pilot 5 use cases / 3 týdny

> Validační experiment. Jasná odpověď: funguje systém nebo potřebuje úpravu? Žádné spekulace, jen data ze 3 týdnů reálného běhu.

**Aktivní čas celkem:** ~6-7 hod (spread napříč 3 týdny). **Vrstva:** Validate.

> **Honest call:** "3 týdny" v briefu je elapsed publikační okno, ne aktivní čas. Sám pracuju ~2 hod v prvním týdnu na přípravu, pak ~1 hod / týden na publikace + measurements.

---

## Aktivity

### A5.1 Vybrat 5 use cases pro pilot
Mode: ✅ AI-ready
Odhad: 20-30 min (vrstva 2)

Bezprostředně po Fázi 1. Z top 20 (A1.3) vyberu 5 podle pilot-specific kritérií.

Prompt:

```
Z top 20 cases vyber 5 nejvhodnějších pro pilot. Pilot je 3 týdny, publikační okno = 5 postů, cíl = validovat systém.

KRITÉRIA pro pilot (jiné než pro běžnou produkci):

1. DIVERZITA — 5 cases musí pokrýt aspoň 3 různé obory a aspoň 2 různé typy transformace. Jinak nemám validní data.
2. ŠTĚSTÍ NA SIGNAL — preferuj cases, které:
   - Mají kontrarian element (vyvolávají reakci)
   - Mají vysoce relatable kontext (cílovka si to umí představit)
   - Obsahují konkrétní číslo / měřitelný výsledek
3. RIZIKO MANAGEMENT — vyhni se cases s vysokým rizikem misinterpretace (např. compliance / legal sensitive).

Ke každému ze 5 vybraných uveď:
- Jednovětný hook
- Hlavní princip (učí se čtenář co?)
- Predikce: jaký signal očekávám (lead / komentář s use case / share / sdílení rozporu)
- Cílovka, na kterou míříme

A 5 cases, které jsem vyřadil + 1 větný důvod proč.
```

**Deliverable:** Pilot shortlist 5 cases + predikce signal per case.

---

### A5.2 Připravit balíčky (5 × Fáze 2 šablona)
Mode: ✅ AI-ready
Odhad: 60-90 min batch (vrstva 2-3)

Pro každý ze 5 cases proženu šablonu z A2.2 → 4 výstupy → fact-check (A2.3) → revize.

Batch processing v Claude Project — všech 5 cases v jedné session, jeden po druhém. Mezi case-1 a case-5 mám prostor iterovat prompt, pokud něco drhne.

Checklist na pilot (jiné než běžná produkce):
- [ ] Pro každý balíček: záznam predikce signal (co očekávám) + datum publikace
- [ ] EN blog intro pilot omezit na 2 cases ze 5 (zbytek CZ only) — jinak je publikační okno přetížené
- [ ] UGC video brief připravit pro 1 case (potřebuje koordinaci s případným klientem AIbility, kdo to natočí)

**Deliverable:** 5 kompletních content balíčků + scheduling sheet.

---

### A5.3 Publikace + signal measurement
Mode: 👤 Human-led (publikace) + 🤝 Hybrid (measurement)
Odhad: ~30 min / týden × 3 týdny = 90 min

Rytmus publikace:
- Týden 1: pondělí + čtvrtek (case 1 + case 2)
- Týden 2: pondělí + středa (case 3 + případový UGC) + pátek (case 4)
- Týden 3: pondělí (case 5) + týdenní synthesis post v pátek

Měření jde do Notion Content Signal DB (z A4.1). Po každém postu 30 vteřin zápis.

Prompt na týdenní synthesis post (Týden 3, pátek):

```
Z 5 pilotních postů + signal dat vytvoř krátký synthesis post pro LinkedIn:

"Tři týdny, 5 use cases, X signalu. Co jsem se naučil/a o tom, který obsah z naší knihovny rezonuje a proč."

200 slov. Konkrétní data, žádné generika. Ne sebechvála — analýza.
```

**Deliverable:** 5 publikovaných balíčků + signal log + synthesis post.

---

### A5.4 Pilot retro + go/no-go pro plný spin-up
Mode: 🤝 Hybrid
Odhad: 60 min (vrstva 2-3)

Konec týdne 3. Validace: byl systém úspěšný?

Prompt:

```
Vstupy:
- 5 pilotních cases s predikcí signal
- Skutečný signal log z Content Signal DB
- Tone a brand consistency review (vizuální projití 5 postů)

Odpověz:

1. PREDIKCE vs. REALITA — která case overshotla / undershotla predikci o víc než 50 %? Důvody.
2. SIGNAL QUALITY — kolik %  signalu bylo "vanity" (lajky) vs. "kvalitní" (DM, komentář s use case, lead)?
3. SYSTÉM HEALTH — kde drhla šablona? Kde fact-check chytil reálný issue? Kde brand voice driftoval?
4. ROI — kolik hodin aktivního času celkem? Kolik z 5 postů vygenerovalo měřitelnou hodnotu (lead / brand awareness / komunitní engagement)?
5. GO / NO-GO — doporučení:
   - GO bez úprav: pokud kvalitní signal > predikce a systém zdravý
   - GO s úpravami: pokud signal solidní ale systém má 1-2 issues
   - PAUSE + iterace: pokud signal slabý a issues vážné
   - NO-GO: pokud systém nefungoval (málo pravděpodobné, ale poctivá option)
```

**Deliverable:** Pilot retro doc + rozhodnutí pro AIbility / Filipa.

---

## Po Fázi 5 mám

- 5 publikovaných balíčků (LinkedIn + 5 newsletter sekce + 2 EN blog intro + 1 UGC brief)
- Signal data: predikce vs. realita
- Health check celého systému (Fáze 1-4)
- Go/no-go rozhodnutí + akční plán dalšího kvartálu

**Pokud GO → přejít na produkční rytmus podle Fáze 4 loop.**
