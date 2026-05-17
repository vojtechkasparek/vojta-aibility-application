# WBS — Jak spustit content systém pro AIbility

> Operační rozpad fází ze [strategic-brief.md](../strategic-brief.md). Každá aktivita má mode, odhad v aktivním čase a ready-to-use prompt.

---

## Kde začít

Tři quick wins — vysoký dopad, nízká složitost, žádné dependencies navzájem:

1. **A1.1 Ingest use cases do strukturované báze** — bez tohohle nic dalšího nedává smysl. ~20 min aktivního času. Zlomí 80 % paralýzy.
2. **A2.1 Postavit Claude Project s brand kontextem** — jednorázový setup, pak ho používám měsíce. ~60 min.
3. **A5.1 Vybrat 5 use cases pro pilot** — bezprostředně po A1. Dává hmatatelný cíl pro celý systém. ~20 min.

Pondělí spustím A1 a A2 paralelně, ve středu vybírám pilot, v pátek první draft.

---

## Mapa fází


| Fáze                    | Cíl                               | Vrstva              | Aktivní čas           | Soubor                                               |
| ----------------------- | --------------------------------- | ------------------- | --------------------- | ---------------------------------------------------- |
| 1. Zmapovat & třídit    | Z 2000 cases → strukturovaná báze | Build               | ~90 min               | [01-zmapovat-tridit.md](01-zmapovat-tridit.md)       |
| 2. Content pipeline     | Šablona "1 case → 4 formáty"      | Build               | ~3 hod                | [02-content-pipeline.md](02-content-pipeline.md)     |
| 3. Vícejazyčná vrstva   | Lokalizace, ne překlad            | Build (extension)   | ~90 min               | [03-vicejazycna-vrstva.md](03-vicejazycna-vrstva.md) |
| 4. Systém, který se učí | Týdenní + kvartální loop          | Operate (recurring) | ~30 min/týden         | [04-system-co-se-uci.md](04-system-co-se-uci.md)     |
| 5. Pilot 5 use cases    | Validační experiment              | Validate            | ~6 hod / 3 týdny okno | [05-pilot-3-tydny.md](05-pilot-3-tydny.md)           |


**Build (1-3) je ~6 hodin aktivního času.** Ne týdny. Když odpadnou meetingy, hotovo za jeden den.

---

## Úskalí

**1. Native speaker review pro DE/PL/EN.**
Sám to nezvládnu na úroveň, kterou top-tier obsah vyžaduje. Bez síťě reviewerů Fáze 3 nefunguje. Řešení v [03-vicejazycna-vrstva.md](03-vicejazycna-vrstva.md) — buď AIbility má kontakty, nebo musíme buildovat reviewer pool.

**2. Signal quality v Fázi 4.**  
LinkedIn vanity metriky (lajky) nejsou signal. Skutečný signal = DM, share s komentářem, follow-up dotaz. To se měří jinak a chce to disciplínu nebo další systém. Detail v [04-system-co-se-uci.md](04-system-co-se-uci.md).

**3. Brand voice consistency napříč 100+ posty.**
Claude Project drift po desítkách výstupů — hlas se pomalu rozpouští. Nutné re-anchoring každých ~30 výstupů. Cca 15 min práce, ale snadno zapomenutelné. Zařazeno do operačního loopu.

---

*— Vojta*