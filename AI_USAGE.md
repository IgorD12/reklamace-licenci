# Využití AI

## Nástroje

- OpenAI Codex (asistent pro programování v této relaci).

## Hlavní zadání

Uživatel poskytl specifikaci aplikace pro reklamace softwarových licencí: české React/Vite rozhraní, workflow TO-BE, lokální persistence, demo případy, simulované integrace, dokumentaci, ověřovací protokol a GitHub Pages.

## AI asistence a lidská kontrola

AI připravila strukturu Vite/React, komponenty přehledu, evidence, formuláře, detailu případu a procesu, pomocné moduly pro persistenci a pravidla rozhodování, styly, dokumentaci a workflow GitHub Actions. Návrh i zdrojový kód musí před odevzdáním zkontrolovat autoři.

Při průběžné kontrole byl opraven konflikt názvu funkce potvrzení operace s nativním potvrzovacím dialogem resetu demo dat. Kontrola příloh byla navržena jako simulovaná metadata bez ukládání obsahu. Záměrně se nepoužívá AI ani náhodná logika pro rozhodnutí.

## Ověření a omezení

V tomto prostředí nebyl dostupný příkaz `npm`. Pokus o použití přibaleného pnpm nedokončil instalaci: npm registry nebylo dosažitelné (DNS `ENOTFOUND`). Základní syntaktická kontrola Node.js prošla pro `src/services.js` a `vite.config.js`; Node neumí přímo zkontrolovat JSX soubory bez příslušného překladače. Nelze proto tvrdit, že aplikace byla spuštěna, že proběhl Vite build ani automatizované nebo ruční scénářové testování. Funkční testy musí autoři provést podle `TEST_PROTOCOL.md` po `npm install`. Rozhodnutí, ověření licence, operace a oznámení jsou pouze lokální simulace. Uživatelé aplikace nejsou autentizováni.
