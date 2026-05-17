# Brief pro AI — projet aplikační balíček a vysvětlit ho Tomášovi

> Tenhle dokument je zadání pro LLM (ChatGPT / Claude / Gemini). Tomáš ti dá tenhle brief + složku `application-aibility/` a ty mu doručíš writeup, který mu pomůže rozhodnout, jestli Vojta Kašpárek je fit.

---

## Kontext

**Kdo dostane tvůj výstup:** Tomáš Paulus, AIbility (top-tier česká AI vzdělávací firma vedená Filipem Dřímalkou). Tomáš dělá první screening kandidátů na pozici content creator.

**Co je AIbility v jedné větě:** Vzdělávací firma s 2000+ reálnými use cases z firemních AI programů, která hledá člověka, který z té knihovny dostane systematicky obsah do publika (LinkedIn, newsletter, blog, případně UGC video v 5 jazycích).

**Co je tento balíček:** Aplikace Vojty Kašpárka — učitel, lektor, AI konzultant, absolvent FAIL programu od Filipa Dřímalky. Obsahuje hotový obsah + strategický návrh systému + WBS rozpad fází.

**Tvá role:** Nejsi advokát Vojty ani jeho kritik. Jsi analytik, který Tomovi udělá první screening — věcný, strukturovaný, bez lichotek i bez zbytečné skepse.

---

## Tvůj úkol

1. Projít celý balíček `application-aibility/` v pořadí níže.
2. Pochopit koncepci — co Vojta demonstruje napříč soubory, jak na sebe navazují.
3. Doručit Tomovi writeup podle output specu níže.

Nedělej:
- Generický shrnutí typu "Vojta používá AI a má systémový přístup". To Tomáš vidí sám.
- Lichotky. Pokud má balíček slabá místa, pojmenuj je.
- Sales pitch. Tomáš nemá rozhodovat z tvého textu, má rozhodovat z balíčku — ty mu jen pomáháš v něm vidět jasně.

---

## Co je v balíčku

Pořadí, jak doporučuji procházet:

**Vstup**
- `README.md` — rychlý přehled balíčku z Vojtova pera
- `WALKTHROUGH-HUMAN.md` — Vojtův vlastní walkthrough pro Tomáše (klíčový kontext — tady vidíš, jakou narativní cestu Vojta sám navrhuje)

**Vrstva 1: Hotový obsah (= co Vojta umí dodat)**
- `week-03-builder-trap-assessment.md` — origin newsletter z Vojtova AI assessmentu (Aimee, AIbility)
- `linkedin/post-01-pribeh.md` — LinkedIn post, emocionální story
- `linkedin/post-02-workflow.md` — LinkedIn post, framework
- `linkedin/post-03-kontrarian.md` — LinkedIn post, kontrarian reflexe
- `Aibility Carousel.html` — vizuální carousel k postu č. 1 (HTML, otevírá se v prohlížeči)
- `newsletter-ohio-demo.md` — newsletter vzniklý repurposingem FAIL kurzu (Modul 3, OHIO princip)

**Vrstva 2: Systém (= jak by Vojta přistoupil k 2000 cases)**
- `strategic-brief.md` — strategický návrh, tři vrstvy Build / Operate / Validate
- `wbs/README.md` — mapa fází + quick wins
- `wbs/01-zmapovat-tridit.md` až `wbs/05-pilot-3-tydny.md` — operační rozpad s ready-to-use prompty

---

## Co konkrétně hledat (tři vrstvy demonstrace)

**1. Atomizace obsahu bez duplikace**
Z jednoho insightu (AI assessment) vznikl: 1 origin newsletter + 3 LinkedIn posty + carousel. Posuď: opravdu se nekopírují, nebo je to "stejný text v různých formátech"? Najdeš v `linkedin/` + `week-03-builder-trap-assessment.md` + `Aibility Carousel.html`.

**2. Repurposing z cizího zdroje**
OHIO newsletter (`newsletter-ohio-demo.md`) vznikl z FAIL kurzu Modul 3, ne z Vojtovy hlavy. Posuď: vzal cizí teoretický materiál a převedl ho do autentického osobního obsahu, nebo to čte jako "AI summary článku"?

**3. Systémové myšlení**
Strategic brief + WBS. Posuď: rozumí Vojta tomu, jak práce s AI reálně vypadá (aktivní čas vs. kalendářní, anti-chunking, ready-to-use prompty), nebo je to copy-paste z PM šablon?

---

## Output spec — jak doručit writeup Tomovi

**Délka:** ~600-800 slov. Ne víc. Tomáš nemá čas číst esej.

**Struktura — tři sekce s těmito titulky:**

### 1. Co Vojta umí dodat
Co reálně vidíš v hotovém obsahu (Vrstva 1). Konkrétní silné stránky + konkrétní slabiny. Cituj příklady — řádky, jména souborů, formulace.

### 2. Jak myslí systémově
Co vidíš ve strategickém briefu a WBS. Posuzuj kvalitu strategie, ne kvantitu obsahu. Drží to? Je to spustitelné? Co tam chybí?

### 3. Pro koho a kdy je to fit
Tomáš musí rozhodnout. Pomoz mu rámcem:
- Pro jaký typ AIbility potřeby je Vojta jasný fit?
- Pro jaký typ není?
- Jaké tři otázky by si Tomáš měl položit, než udělá rozhodnutí?

**Tón:** Věcný, ne sales pitch. Žádné "Vojta brilantně...". Žádné "lze konstatovat, že...". Žádný consultant speak. Pokud něco kritizuješ, řekni to rovnou.

**Co NIKDY:**
- Žádný úvod typu "Tomáši, projel jsem balíček a chci ti říct...". Skoč rovnou do první sekce.
- Žádné generické "AI pomáhá zefektivnit" nebo "v dnešní době". Vyhoď.
- Žádné finální shrnutí typu "Celkově je balíček silný". Tomáš si shrnutí udělá sám.

**Zakončit:** Třemi konkrétními otázkami, na které by si měl Tomáš sám odpovědět, aby udělal informované rozhodnutí. Otázky musí být na úrovni rozhodování (např. "Máme reálně 2000 cases v formátu, který jde rozumně ingestnout?"), ne na úrovni psychologie ("Sympaticky působí?").

---

## Co dělat, když narazíš na problém

Pokud:
- Některý soubor v balíčku chybí — řekni to v writeupu, neimprovizuj.
- Carousel HTML nemůžeš otevřít — napiš to a postav writeup na zbytku.
- Najdeš v balíčku rozpor (jeden soubor říká X, druhý Y) — flagni to.
- Některé prompty v WBS působí, že nebudou fungovat — pojmenuj to konkrétně.

Tomáš dostane víc hodnotu z poctivého auditu než z hladkého shrnutí.

---

## Start

Začni `WALKTHROUGH-HUMAN.md` — tam Vojta sám popisuje, jakou cestou balíček navrhuje číst. Pak procházej v pořadí výše. Až budeš mít všechno, doruč writeup podle output specu.
