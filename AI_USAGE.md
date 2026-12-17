# Využití AI

## Nástroje

- OpenAI Codex (asistent pro programování v této relaci).

## Hlavní zadání

Uživatel poskytl specifikaci aplikace pro reklamace softwarových licencí: české React/Vite rozhraní, workflow TO-BE, lokální persistence, demo případy, simulované integrace, dokumentaci, ověřovací protokol a GitHub Pages.

## AI asistence a lidská kontrola

AI připravila strukturu Vite/React, komponenty přehledu, evidence, formuláře, detailu případu a procesu, pomocné moduly pro persistenci a pravidla rozhodování, styly, dokumentaci a workflow GitHub Actions. Návrh i zdrojový kód musí před odevzdáním zkontrolovat autoři.

Při průběžné kontrole byl opraven konflikt názvu funkce potvrzení operace s nativním potvrzovacím dialogem resetu demo dat. Kontrola příloh byla navržena jako simulovaná metadata bez ukládání obsahu. Záměrně se nepoužívá AI ani náhodná logika pro rozhodnutí.

## Ověření a omezení

V prostředí chyběl npm CLI. Závislosti byly nainstalovány pomocí pnpm 11.25.0 s `--node-linker=hoisted`; production build Vite 8.4.4 uspěl. Při otevření aplikace v prohlížeči byl nalezen runtime pád při vykreslování ikon Lucide; kód byl opraven přes `React.createElement`. Následná smoke kontrola potvrdila vykreslení přehledu, statistik a demo tabulky. Kompletní scénáře níže nebyly provedeny. Ověření licencí, operace a oznámení zůstávají simulované; autentizace není implementována.
