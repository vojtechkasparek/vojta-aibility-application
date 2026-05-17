# Fáze 2: Content pipeline

> Šablona "1 use case → 4 formáty bez duplikace". Jednou postavená, pak měsíce iterovaná.   
> Tohle je srdce systému — vše ostatní je vstup nebo výstup.

**Aktivní čas celkem:** ~3 hod. **Vrstva:** Build, jednorázové (potom recurring použití).

---

## Aktivity

### A2.1 Claude Project s brand kontextem AIbility

Mode: 🤝 Hybrid
Odhad: 60-75 min (vrstva 2)

Bez tohoto kroku tone of voice driftuje napříč desítkami výstupů.   
Cíl: jeden Claude Project, který držím AIbility brand identity, kdykoli generuje.

Vstupy do projektu (uploady):

- 20 nejlepších publikovaných postů AIbility (LinkedIn + newsletter)
- Brand bible / tone of voice dokument (pokud existuje, jinak vytváříme)
- 5 testimonials s plným kontextem
- Konkurenční benchmark: 5 silných postů od podobných hráčů (kontrast)

Prompt pro extrakci voice (spustit po uploadu):

```
Jsi mi pomáhal vyextrahovat tone of voice AIbility. Projdi nahrané materiály a sestav brand voice cheat sheet:

1. RHYTHM — jak vypadá typická věta? Krátká / dlouhá / mix? Příklady ze zdrojů.
2. SLOVNÍK — 15 slov a frází, které AIbility používá opakovaně. + 15 slov, kterým se vyhýbá (i když by čtenář čekal).
3. OPENERS — 5 typů, jak AIbility začíná posty (hook, příběh, kontrarian, otázka, číslo).
4. CLOSERS — 3 typy, jak končí (CTA / otázka / filozofie).
5. EMOJI POLITIKA — kdy ano, kdy ne, kolik max.
6. NEDOTKNUTELNÉ — co AIbility NIKDY nedělá (claim bez opory, generika, korpošpalek).
7. DNA — 1 věta, která zachycuje proč to zní jako AIbility, ne jako kdokoli jiný.

Výstup: 1 stránka markdown. Uložím to jako system prompt pro všechny další generace.
```

Pak doladím: brand voice cheat sheet ručně přečíst + případně doplnit věci, které ve zdrojích nebyly, ale Filip / Tom je považuje za důležité.

**Deliverable:** Claude Project "AIbility Content" + brand voice cheat sheet jako system prompt.

---

### A2.2 Šablona "1 case → 4 formáty"

Mode: 🤝 Hybrid
Odhad: 60-90 min (vrstva 2-3)

Z briefu: LinkedIn (emocionální post), newsletter odstavec (workflow), blog intro EN (systémový pohled), UGC brief (60s, 3 otázky).

Postavím šablonu jako jeden multi-output prompt, ne 4 samostatné.

Prompt (vložit do Claude Project):

```
Použiješ AIbility brand voice (system prompt). Dostaneš 1 use case. Vygeneruj 4 výstupy. Žádný se nesmí překrývat víc než 20 % obsahem.

VSTUP:
[case description: kdo, co dělal před, co změnil, co nastalo po, číslo / detail / emoce]

VÝSTUPY (v tomto pořadí):

1. LINKEDIN POST (CZ) — 180-220 slov.
Úhel: emocionální oblouk (odpor → posun → výsledek).
Struktura: hook 1 věta → příběh 3-5 vět → pointa 2 věty → otázka.
Použij konkrétní jméno / číslo z case. Žádné generické "uvědomil si".

2. NEWSLETTER ODSTAVEC (CZ/SK) — 280-320 slov.
Úhel: konkrétní workflow — co přesně dělal/a, jaký byl výstup, jak to opakuje.
Struktura: situace → překážka → workflow krok 1, 2, 3 → měřitelný výsledek → co z toho čtenář vezme.

3. BLOG INTRO (EN) — 380-420 slov.
Úhel: systémová perspektiva — proč tohle zafungovalo (princip), kde se to dá replikovat.
Struktura: opener s hookem → kontext (proč to čtenáře má zajímat) → příběh komprimovaně → princip pojmenovaný 1 větou → tease "in this article we'll cover..."

4. UGC VIDEO BRIEF — bullet script, 60-70 sekund.
Struktura: 3 otázky pro respondenta + 5 visual cues (kde sedí, co ukazuje, jaké emoce na key beats) + 1 CTA. Žádný script word-by-word — to ničí autenticitu.

KONTROLA před výstupem:
- Žádné dva výstupy nezačínají stejnou metaforou
- Každý má jiný úhel pohledu, nejen jiný formát
- Žádný neobsahuje claim, který v case není explicitně podložený
- Žádné consultant speak (synergy, leverage, win-win)
```

Pak doladím: první použití šablony pečlivě kontroluju a iteruj prompt podle toho, kde drhne. Cíl: po 5 iteracích je prompt stabilní.

**Deliverable:** Multi-output prompt v Claude Project + 5 testovacích běhů na top 5 cases.

---

### A2.3 Fact-check agent jako quality gate

Mode: ✅ AI-ready
Odhad: 30-45 min (vrstva 2)

Z [week-03-builder-trap-assessment.md](../../obsahovy-system/published/week-03-builder-trap-assessment.md) — fact-check agent neptá se "je to dobré", ptá se "kde se to může mýlit". Používám jiný model než ten, co generoval (GPT-5 nebo Gemini, ne Claude).

Prompt (vlož do druhého modelu jako samostatný step):

```
Jsi fact-check agent pro AIbility content. Tvá práce není chválit. Tvá práce je najít, kde to může selhat.

Dostaneš 4 výstupy (LinkedIn, newsletter, blog, UGC brief) generované z 1 use case. Použij original case jako jediný zdroj pravdy.

KONTROLY:

A. Faktické přesnosti
- Každé číslo v textu je ve zdroji? Pokud ne → flag.
- Každé jméno / firma / role je ve zdroji? Pokud ne → flag.
- Každý citát je doslovný? Pokud parafrázuješ, jsi explicitní? Pokud ne → flag.

B. Claim risk
- Generalizuje text z jednoho case na "všichni / většina / typicky"? → flag s návrhem zjemnění.
- Slibuje text výsledek, který v case není garantovaný? → flag.
- Používá superlativy bez opory ("nejlepší", "průlomový")? → flag.

C. Brand risk
- Je tam consultant speak? Vyjmenuj kde.
- Zní někde text jako kdokoli jiný (generic AI babbling)? Vyjmenuj kde.
- Porušuje text něco z brand voice cheat sheet? Vyjmenuj.

D. Educational integrity (Vojtův unikátní filter)
- Učí text čtenáře něco přenositelného, nebo jen oslavuje "AI je super"?
- Když si čtenář vezme jen 1 myšlenku, je to konkrétní princip, nebo prázdný dojem?

E. GDPR a consent
- Je v textu jméno osoby nebo firmy, která nebyla explicitně souhlasná s publikací? → flag.
- Odhaluje text citlivé informace (finanční data, interní procesy, osobní situace), které nejsou v původním consent scope? → flag.
- Pokud nelze consent ověřit: anonymizovat nebo přeskočit.

VÝSTUP: tabulka pole | severity (low/med/high) | konkrétní citace | návrh opravy.
```

**Deliverable:** Fact-check prompt + workflow "generate → fact-check → revise → publish" zafixovaný v Claude Project README.

---

## Po Fázi 2 mám

- Claude Project s brand voice cheat sheet
- Multi-output šablonu, která z 1 case udělá 4 formáty bez duplikace
- Fact-check agent jako quality gate před publikací
- Otestováno na 5 cases ze shortlistu z Fáze 1

**Pokračuju Fází 3 → rozšířit šablonu o vícejazyčnost. Nebo skočím rovnou do Fáze 5 pilot a 3 přidám později.**