# Fáze 1: Zmapovat & třídit

> Z 2000 use cases udělat strukturovanou bázi, ve které najdu top obsah za 30 vteřin. Bez tohohle všechno ostatní stojí.

**Aktivní čas celkem:** ~90 min. **Vrstva:** Build, jednorázové.

---

## Aktivity

### A1.1 Ingest do NotebookLM

Mode: ✅ AI-ready
Odhad: 15-20 min (vrstva 1)

Use cases nahrát do NotebookLM jako sources. Pokud jsou cases v Notion/Sheets, nejdřív export do md.

**Kapacitní limit:** NotebookLM má limit 50 zdrojů na notebook. Pokud je každý use case samostatný dokument, 2000 cases = ~40 notebooků — nereálné.   
Workaround:

- Cases jsou v exportu jako jeden nebo několik souborů (ideální — 1-3 uploady)
- Cases jsou v databázi s exportem (Notion DB export = jeden JSON/CSV — jeden upload)
- Cases jsou po kusech → alternativní architektura: Airtable + Claude se search, nebo Cursor s RAG

Přesný formát zjistím na kick-offu. Prompt níže platí pro všechny varianty — mění se jen způsob ingestu, ne logika dotazování.

Prompt do NotebookLM po ingestu:

```
Mám tu 2000 use cases z AIbility programů. Projdi je a odpověz:

1. Kolik mám reálně unikátních cases (vs. duplicity)?
2. Jaká je distribuce podle oboru (firma vs. školství vs. živnostníci vs. veřejná správa)?
3. Jaká je distribuce podle typu (úspora času / WOW moment / change management / technický breakthrough / failed attempt)?
4. Top 10 cases s největším narativním potenciálem (silný před/po + konkrétní příběh + přenositelné poučení).

Pro každý top case uveď: jednovětný teaser, proč rezonuje, který formát mu sedne nejvíc.
```

**Deliverable:** NotebookLM source set + první mapa toho, co tam reálně mám.

---

### A1.2 Tagging struktura + clustery

Mode: 🤝 Hybrid
Odhad: 30-45 min (vrstva 2)

Strukturu nedělám manuálně. NotebookLM mi navrhne, já reviduju.

Prompt:

```
Na základě těch 2000 cases navrhni tagging schéma na 3 osách:

OSA A — Obor: jakých oborů se cases týkají? Max 8 kategorií.
OSA B — Typ transformace: co se v case stalo? Max 6 kategorií (návrh: WOW moment, úspora času, change management, nová možnost, failed attempt + poučení, validace existujícího procesu).
OSA C — Cílovka pro obsah: kdo z toho má největší hodnotu? Max 5 cílovek (návrh: solo praktik, manažer týmu, vedení firmy, lektor/konzultant, veřejnost).

Ke každé kategorii uveď: definici (1 věta), 3 ukázkové cases z mého setu, kolik cases tam padá.

Když by se nějaká kategorie překrývala s jinou, řekni to a navrhni sjednocení.
```

Final tuning: tagy zrevidovat ručně (15 min), případně sjednotit duplicitní kategorie. Tagy uložit do Notion DB jako jednoduchou tabulku case_id → 3 tagy.

**Deliverable:** Tagging schéma + clusterovaná báze v Notion (nebo Airtable).

---

### A1.3 Top 20 cases pro content + mapa gaps

Mode: ✅ AI-ready
Odhad: 25-30 min (vrstva 2)

Tohle je v podstatě finální shortlist pro Fázi 5 a backlog pro běžnou produkci.

Prompt:

```
Z tagované báze 2000 cases vyber:

A. TOP 20 cases s nejvyšším content potenciálem.
Kritéria (váž rovnoměrně):
- Konkrétnost: má jméno, číslo, situaci — ne abstrakce
- Přenositelnost: cizí čtenář si to umí představit ve svém kontextu
- Emocionální oblouk: obsahuje napětí (odpor / pochybnost / překvapení) a jeho rozuzlení
- Vzdělávací jádro: dá se z toho odvodit princip, ne jen "AI je super"

Ke každému case uveď: jednovětný hook, proč je v top 20, který formát (LinkedIn / newsletter / blog / UGC video), který obor, kterou cílovku.

B. CONTENT GAPS:
Kombinace [obor × cílovka × typ transformace], které mám v cases pokryté, ale nemám pro ně publikovaný obsah. Top 10 gaps seřaď podle:
- Velikosti cílovky (kolik lidí to oslovuje)
- Síly cases v daném gapu (kolik silných příběhů tam mám)
```

**Deliverable:** Top 20 shortlist + Content gap mapa = backlog na nejbližší 2-3 měsíce.

---

## Po Fázi 1 mám

- NotebookLM bázi se 2000 cases jako searchable corpus
- Tagging schéma + tagované cases v Notion DB
- Shortlist 20 cases pro pilot a první vlnu publikací
- Mapu gaps = roadmap dalších témat

**Pokračuju Fází 2 → postavit šablonu, která z 1 case udělá 4 formáty.**