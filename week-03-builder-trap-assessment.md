# Obsahový balíček — Týden 3

# Stavím rychleji, než stíhám přemýšlet

> Série: Co jsem po FAILu začal dělat jinak | Týden 3 (úhel: builder trap + validace)

---

## Mini-brief

**Insight týdne:** Stavím rychleji, než stíhám ověřovat — a to jsem sám neviděl, dokud mi to nepřeklopilo na čísla dlouhé poslechnutí + assessment.

**Předtím:** Agenti, workflow na Vercelu, Cursor pipeline, večer s brutálním Excelem a stovkami NIS2 řádků — **output ready**. Identita: cítím se jako **Tvůrce**. Validace spíš náhodná než rutina.

**Zlom:** Po cca **30 minutách** řeči do AI assessmentu vedle sebe **Systémy: 85**, **Myšlení: 65**. Nejvíc mě neštípla etyketa „AI Architekt“ vs. „Tvůrce“, ale **dvacet bodů rozdílu** — překlad: umím postavit řetězec, který funguje, ale **nemám systematickou rutinu ověřit, že je výstup fakticky správně**.

**Teď dělám jinak:** Do každého workflow přidávám jeden krok: **fact-check agent** — jiný model, jiný prompt. Neptá se „je to dobré?“, ptá se **„kde se to může mýlit?“**

**Příklad z praxe:** Agent pro rozhovor s klientem → výstup na GitHub → druhý agent audit — běží to. Chybějící vrstva byla **tvrdá kontrola pravdivosti / rizik**, ne další feature.

**Cílová skupina:** Učitelé a AI praktici, kteří už staví; lektoři, kteří řeší compliance a reálné výstupy.

**Hlavní message:** Čím rychleji stavíš, tím snáz **builder trap** — a pokročilí mají často stejnou slepotu. Číslo nepřemluvíš; rutina ano.

---

## Newsletter

**Pracovní název:** AI vidí to, co mě uniká.

**Hook:** Stavím rychleji, než stíhám přemýšlet.

---

# Stavím rychleji, než stíhám přemýšlet

A vůbec jsem to netušil — dokud mě neupozornil můj **AI assessment** do AIbility.

S Aimee (agentem vedoucím rozhovor) jsem si povídal asi **třicet minut**.   
O agentech, co stavím a publikuju na **Vercelu**. 
O workflows v **Cursoru**, kde jeden agent učí druhého můj **tone of voice**. 
O večeru, kdy jsem porovnal stovky **NIS2** požadavků z rozsáhlého Excelu.

**Aimee** mě označila za **AI Architekta**. Což mě překvapilo, protože já sám se dlouhodobě vnímám spíš jako tvůrce. 

To ale nebylo to, co mě zarazilo.

Byly tyto dvě čísla vedle sebe.

**Systémy: 85.**  
**Myšlení: 65.**

Dvacet bodů rozdílu. Černé na bílém.
Bum - in your face.

---

## O čem to vypovídá?

V praxi to vypadá takto: postavím agenta, který si povídá s klientem, uloží výstup na **GitHub**, jiný agent ho **zaudituje**. Funguje to. Přidám krok, přidám nástroj, rozvíjím orchestraci.

Jenže jsem neměl jednu věc jako **opakovatelný návyk**: systematicky kontrolovat, že to, co AI vyplivne ven, je **fakticky** v pořádku — ne „hezké“, ne „průměrné“, ale **SPRÁVNÉ**.

Pojmenoval bych to **builder trap**.

Ne že bych nestrávil čas přemýšlením. Ale stavba řešení bere kyslík mozku. A pokud jsem dostal "looks good" výsledek. Byl jsem s prací hotový. Chybí mi ověřování.

---

## V čem mi Aimee pomohla

Report nebyl motivační citát ani planná pochvala.

Bylo to věcné pojmenování skryté reality, kterou jsem dřív přehlížel (vlastně jsem ani nevěděl, že tam je) 😂 

**Skóre 76/100** zní dobře. **Top 23 %** zní ještě líp.

Ale není to důvod, proč o tom píšu.

Píšu o tom proto, že jsem **objevil mezeru ve své práci s AI**. Dost možná ji tam máš taky...

Postavit dnes funkční řešení jde rychle. Výsledek vypadá na první pohled dobře. Je ale potřeba se nad výstupy pozastavit a položit si otázku, jestli opravdu tvořím top-tier obsah, za který se můžu postavit. Nebo jen další generický slob.

Jasně, teď se tvářím chytře.
Ale bez **AI assessment** od AIbility bych tak chytrý nebyl 😂

---

## Co měním

Do **každé workflow** jsem přidal jeden krok navíc.

**Fact-check agent.**

Je přísný, je kritický a má za úkol hledat mezery ve výstupech jeho digitálních kolegů.
V kolektivu agentů to nejspíš bude ten nejméně oblíbený 😁
Ale je mega potřebný.

---

## Co z toho můžeš vzít ty

Newslettery píšu ze dvou důvodů:

- abych integroval nové poznatky
- aby ses ty mohl poučit z mých chyb

A dnešní lekce je jednoduchá. Vezmi prompt **fact-check agenta** a přidej ho do svých workflows.

[👉 https://www.notion.so/Fact-Check-Agent-36251022ac94802786ecf8d29efa7685?source=copy_link](https://www.notion.so/Fact-Check-Agent-36251022ac94802786ecf8d29efa7685?source=copy_link)

A nebo si postav vlastního. Hlavní message je jasná.

**Kontrola výstupů je nutná fáze celého procestu práce s AI.**

Díky Aimee, píšu si 🙂
*— Vojta*