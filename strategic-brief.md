# Strategický brief: Jak bych přistoupil k 2000 use cases AIbility

> Vojta Kašpárek | Květen 2026  
> Připraveno jako součást výběrka na pozici content creator

**Jak to spustit:** Operační rozpad fází s ready-to-use prompty a odhady v aktivním čase → `[wbs/README.md](wbs/README.md)`

---

## Diagnóza situace

Tomáš Paulus píše: *"Máme 2000 use cases, desítky testimonials, obrovské množství obsahu. Víme, že se to dá repurposovat, víme jak. Ale nemáme mentální energii a čas to ladit."*

**To je příležitost pro OHIO.**

Obsah existuje. Systém na jeho zpracování ne. 

Cíl 👉 **tvorba systému, který není závislý na osobě content creatora a vužívá data Aibility jako motor.**

---

## Jak bych k tomu přistoupil

Tři vrstvy. Build (jednorázové) → Operate (recurring) → Validate (experiment).

### Build — ~6 hod aktivního času celkem

Ne týdny. Šest hodin aktivního AI času.

1. **Zmapovat a vytřídit.** 2000 cases do strukturované báze, tagging schéma, shortlist top 20 + mapa content gaps.

*~90 min.* → `[wbs/01-zmapovat-tridit.md](wbs/01-zmapovat-tridit.md)`

> Přesný ingest workflow závisí na formátu dat. AIbility je AI-first firma — předpokládám AI-friendly formát. Pokud ne, WBS počítá s alternativní architekturou. Upřesním na kick-offu.

1. **Content pipeline.** Claude Project s brand voice AIbility + šablona "1 case → 4 formáty bez duplikace" + fact-check quality gate. *~3 hod.* → `[wbs/02-content-pipeline.md](wbs/02-content-pipeline.md)`

> Brand voice vycházím z existujícího content manuálu, pokud AIbility má. Pokud ne, vytvořím ho jako první výstup Claude Projectu — je to hodina práce, ne měsíc.

1. **Vícejazyčná vrstva.** Lokalizace, ne překlad. Reviewer pool pro DE/EN/PL (SK zvládne Claude). *~90 min setupu, pak per piece.* → `[wbs/03-vicejazycna-vrstva.md](wbs/03-vicejazycna-vrstva.md)`

> Heads-up: Vícejazyčná vrstva NENÍ plnokrevná fáze. Je to rozšíření Claude Projectu. Drží si vlastní soubor, protože má specifická úskalí (reviewer SLA, kulturní brief), ale operačně je to jeden setup, ne další chunk práce.

> GDPR a consent: Pracuju s příběhy reálných lidí — a vím, že to není samozřejmost. Součástí systému od začátku je jasná mapa toho, co smím publikovat a co ne. Buď na základě existujícího souhlasu z AIbility programů, nebo s procesem jak to dohledat.

### Operate — recurring loop, ne fáze

Jakmile Build běží, systém se musí učit. Signal capture → týdenní review → iterace.

- **Signal ≠ lajky.** Signal = DM, share s komentářem, follow-up dotaz. To se měří jinak.
- **Týdenní review:** 20-30 min, pondělí ráno. Co rezonovalo, co ne, co dál.
- **Kvartální retro:** 60 min, brand voice drift check, system tune-ups.

→ `[wbs/04-system-co-se-uci.md](wbs/04-system-co-se-uci.md)`

### Validate — pilot 5 use cases

Než to nasadíme naplno, jeden ostrý experiment. 5 cases × 4 formáty, 3 týdny publikační okno, ~6 hod aktivního času.

Cíl není "vypadat dobře". Cíl je **predikce vs. realita** — pojmenovat predikci signal pro každý case a po 3 týdnech ověřit, jestli systém produkuje kvalitu, na kterou jsem sázel.

→ `[wbs/05-pilot-3-tydny.md](wbs/05-pilot-3-tydny.md)`

---

## Co já do toho přináším

**Educator perspective jako quality filter.**

Ne každý AI příběh nese vzdělávací insight. Hodně use cases bude ve stylu "ušetřili jsme čas" — a to je validní, ale nestačí na obsah, který vzdělává.

Poznám rozdíl mezi casem, který říká "AI je skvělá" a casem, který ukáže **proč a jak** — a to je obsah, který lidé sdílejí, vrátí se k němu a změní jím chování.

To je rovina, kde moje lektorská a konzultační zkušenost přidává hodnotu, kterou copywriter bez vzdělávacího backgroundu nemá.

**Systém, který funguje i beze mě.**

Nedodávám jen obsah. Dodávám systém s dokumentací — Build fáze zahrnuje Claude Project README, přehled promptů a signal workflow. Pokud to AIbility jednou bude chtít předat dalšímu člověku, má co předat.

**Moje konkrétní praxe:**

- **Benteler:** Mapování dvou komplexních Excel souborů s auditními požadavky. Klient přímo: *"…poskytnul nám hotové mapování s excelentním a spolehlivým výsledkem… vysvětlil postup, jak se k danému výsledku dostal, a proto můžeme řešení replikovat."* Real data, real output, replikovatelnost = OHIO v praxi.
- **NaučímeAI a další AI kurzy a školení:** 150+ účastníků, hodnocení lektora 4,62/5. Vím, kde se lidé pří učení AI ztrácí (prompt engineering, agent setup) a co naopak rezonuje (hands-on praxe, šablony k odnesení). To jsou stejné dynamiky, které poženou content rezonanci u AIbility audience.
- **EspressoAI komunita:** desítky konzultací s učiteli → transkripty = data o reálných pain pointech. Přesná analogie k 2000 use cases AIbility, jen v menším měřítku — a já s nimi pracuju jako se surovinou, ne jako s archivem.

---

## První krok

Vybrat 5 nejsilnějších use cases. Připravit pro každý kompletní balíček (LinkedIn + newsletter sekce + EN blog intro). Publikovat. Změřit predikci vs. realitu signal.

Tři týdny publikačního okna, ~6 hod aktivního času. Jasná odpověď: funguje systém, nebo potřebuje úpravu?

Detail postupu → `[wbs/05-pilot-3-tydny.md](wbs/05-pilot-3-tydny.md)`

---

*— Vojta*