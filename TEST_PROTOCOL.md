# Návrh ověřovacího protokolu

**Projekt:** Aplikace pro vyřizování reklamací a vrácení softwarových licencí  
**Autoři:** Artem Antonenko, Ihor Dzhenzherov  
**Rozsah:** Návrh ručních scénářů. Dne 17. 12. 2026 proběhla smoke kontrola otevření aplikace: po opravě vykreslení ikonek se zobrazil přehled a demo tabulka. Kompletní scénáře níže nebyly provedeny.

## Pokrytí procesu TO-BE

Prototyp pokrývá příjem a validaci reklamace, založení případu s prioritou a SLA, paralelní technickou a licenční větev, pravidly řízený návrh rozhodnutí po obou větvích, potvrzení pracovníkem, záznam simulované operace a oznámení a ruční kontrolu při eskalaci. Přílohy se ukládají jen jako metadata. Systém neodesílá e-mail, neprovádí platbu ani nevydává skutečnou licenci.

## Scénář: úspěšné vyřízení

1. Obnovit demo data; otevřít „Nová reklamace“.
2. Vyplnit zákazníka, e-mail, ID licence, produkt, datum, kategorii a popis; přiložit potvrzení nákupu.
3. Odeslat a ověřit ID případu, prioritu, SLA, stav a záznam v evidenci.
4. Obnovit stránku a ověřit zachování případu.
5. V detailu vyplnit reprodukovatelnost, příčinu, dopad, výsledek a doporučenou akci. Spustit ověření licence.
6. Ověřit, že obě větve jsou uloženy a teprve poté lze vytvořit návrh. Návrh zkontrolovat a potvrdit.
7. Ověřit konečný stav, referenci simulované operace, české oznámení a časovou historii.

**Očekávaný výsledek:** data přetrvají po obnovení stránky, rozhodnutí vychází z explicitních pravidel a případ se uzavře jako vyřešený nebo zamítnutý.

## Výjimky

- **Neúplná reklamace:** odeslat prázdný formulář. Aplikace oznámí chybějící údaje a nevytvoří případ. Doplnit pole i přílohu a odeslat znovu.
- **Chyba ověření:** použít licenční ID obsahující `0000` (demo případ `REK-2026-1038`). Po technickém posouzení spustit kontrolu. Očekává se „Licence nenalezena“, ruční kontrola a blokovaný návrh rozhodnutí.
- **SLA:** v aktivním případu zvolit „Simulovat SLA“. Ověřit upozornění a ruční kontrolu; vyplnit důvod a další akci a uložit.

## AI a přezkum

**Nástroj:** OpenAI Codex. **Hlavní zadání:** implementovat specifikovaný český React prototyp workflow reklamací s lokálním úložištěm, deterministickými pravidly, demo daty, dokumentací a GitHub Pages. AI připravila UI, datové funkce, styly, README, tento protokol a deploy workflow. Při kontrole byl opraven konflikt funkcí pro potvrzení operace a reset. Náhodné rozhodování ani AI rozhodování bylo odmítnuto; náhodná hodnota se používá jen jako simulovaná reference. Základní `node --check` prošel pro `src/services.js` a `vite.config.js`; JSX tímto nástrojem zkontrolovat nelze. Production build Vite 8.4.4 byl úspěšně proveden přímým spuštěním po instalaci pnpm 11.25.0 s `--node-linker=hoisted`. Při ručním spuštění byl nalezen a opraven runtime pád způsobený přímým voláním Lucide komponent jako funkcí. Po opravě smoke kontrola v prohlížeči ověřila text nadpisu, osm statistik a čtyři demo záznamy. Scénáře úplného vyřízení a výjimek níže zůstávají k provedení.

## Rozdíly vůči TO-BE a závěr

Není implementována zákaznická výzva k doplnění údajů ani role s autentizací. Licence se ověřuje deterministickou ukázkou podle ID, soubory se neukládají a kontrola SLA neběží na pozadí. Refundace, vydání licence a oznámení nemají vnější účinek. Protokol vyplňte výsledky provedení před exportem do PDF; stručný návrh je připraven k úpravě autorům.
