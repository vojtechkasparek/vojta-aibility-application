# Fáze 4: Systém, který se učí

> **Pozor:** Tohle není fáze. Je to **operační loop**, který běží paralelně se vším dalším. WBS notation "Fáze 4" zachovávám pro konzistenci s briefem, ale realita je recurring activity.

**Aktivní čas:** ~30 min / týden + 60 min / kvartál. **Vrstva:** Operate, recurring.

---

## Aktivity

### A4.1 Signal capture pipeline

Mode: 🤝 Hybrid
Odhad: 30-45 min setup, pak ~0 (auto)

Bez data capture je "systém, který se učí" prázdná deklarace. Definuju, co je signal a kde se ukládá.

**Co je signal (a co ne):**

- ✅ DM s konkrétní otázkou / reakcí na post
- ✅ Komentář s vlastní zkušeností / use case
- ✅ Share s komentářem (kontextualizovaný share, ne tichý)
- ✅ Follow-up email / lead z postu
- ❌ Lajk bez komentáře (vanity)
- ❌ Anonymní impression (taky vanity)

Setup:

- Notion DB "Content Signal" — sloupce: post_link, signal_type, signal_text, who, date, action_taken
- Když přijde signal: 30 vteřin zápis (copy-paste DM, kdo, link na post)
- Volitelně: jednoduchý webhook z LinkedIn / newsletter platformy → Make/Zapier → Notion (ale to je nice-to-have, ne MVP)

Prompt do Notion AI - nebo MCP conection (pro rychlé třídění):

```
Vezmi nové záznamy v Content Signal DB za poslední týden. Pro každý:

1. Klasifikuj signal: dotaz / reakce / sdílení zkušenosti / kritika / lead
2. Identifikuj téma: jakého postu se to týkalo, jaký princip rezonuje
3. Pojmenuj action: vyžaduje odpověď / posloužit jako materiál pro další post / lead pro AIbility / jen zaznamenat
```

**Deliverable:** Notion DB + workflow zápisu + první týden naplněný daty.

---

### A4.2 Týdenní review + iterace contentu

Mode: ✅ AI-ready
Odhad: 20-30 min / týden (vrstva 2)

Každý pátek nebo pondělí. Cíl: víme, co rezonuje, a víme co publikovat příští týden.

Prompt (Claude Project "AIbility Content"):

```
Tady jsou data z Content Signal DB za uplynulý týden + publikované posty:

[paste data]

Odpověz:

1. SIGNAL — který post / téma vygenerovalo nejvíc kvalitního signalu (DM, komentáře s use case, leady)? Top 3 a proč.
2. NESIGNAL — který post nepřinesl nic? Jaká hypotéza proč (špatný úhel? špatný timing? nezajímavé pro cílovku?).
3. EMERGING — z DM a komentářů — jaké NOVÉ téma se opakuje, na které jsem dosud nepublikoval(a)?
4. NEXT — návrh 3 témat pro příští týden:
   - Téma 1: rozvinout best performer
   - Téma 2: pokrýt emerging téma
   - Téma 3: experimentální úhel (kontrarian / personal story / data-heavy)
5. SYSTÉM — co v Claude Project / fact-check agent / brand voice se ukázalo, že nedrží? Co opravit?
```

Pak doladím: 3 navržená témata → 3 cases ze shortlistu / backlogu → A2.2 šablona → publikace.

**Deliverable:** Týdenní log + 3 nové cases nasazené pro publikaci.

---

### A4.3 Kvartální retro + system tune-up

Mode: 👤 Human-led
Odhad: 60 min / kvartál (vrstva 2-3)

Jednou za 3 měsíce. Cíl: systém se vyvíjí, ne aby zkostnatěl.

Checklist:

- Audit brand voice consistency napříč 100+ posty (visual scan + Claude Project samočtení)
- Re-anchoring Claude Project: pokud drift, re-feed s top 10 nejlepších postů z kvartálu
- Update content gaps mapy (vrátit se k A1.3 a aktualizovat)
- Review reviewer pool výkonu (Fáze 3): kdo dodává v SLA, kdo ne
- Review nákladů: kolik mě měsíčně stojí Claude / NotebookLM / Make / reviewerů
- 3 největší overshootem (kde jsem čekal výsledek a nedostal) — důvod, fix

Jak pomůže AI: zpracovat data za kvartál (Claude shrne signal log, identifikuje patterns, navrhne system tune-ups). Já rozhoduju, co reálně změním.

**Deliverable:** Kvartální retro doc + akční seznam 3-5 system tune-upů na další kvartál.

---

## Loop schéma

```
   Publish (Fáze 2 šablona)
       ↓
   Signal capture (A4.1)
       ↓
   Týdenní review (A4.2) ─→ 3 nové cases pro publikaci ─→ zpět nahoru
       ↓
   (každý kvartál)
       ↓
   Kvartální retro (A4.3) ─→ system tune-ups ─→ zpět nahoru
```

Loop běží do té doby, dokud má smysl publikovat — to znamená dokud signal generuje hodnotu, ne metriky pro metriky.