# Aplikace pro vyřizování reklamací a vrácení softwarových licencí

Univerzitní prototyp aplikace, která předvádí přepracovaný proces přijímání a vyřizování reklamací softwarových licencí. Jde o klientskou aplikaci bez serveru; data zůstávají v úložišti prohlížeče.

## Cíle projektu

- Přijmout reklamaci s validací kontaktních, licenčních a nákupních údajů.
- Ukázat paralelní technické posouzení a ověření licence a následné rozhodnutí pracovníka.
- Uchovat historii případu, SLA, výsledek simulované operace a oznámení.

## Technologie

React, JavaScript, Vite, CSS, Lucide React a LocalStorage. Aplikace nepoužívá server, placené API ani externí autentizaci.

## Instalace a místní spuštění

Vyžaduje Node.js 22 nebo novější a pnpm 11.25.0.

```bash
pnpm install
pnpm dev
```

Vite vypíše místní adresu, obvykle `http://localhost:5173`. Produkční sestavení ověříte příkazem `pnpm build`; lokální náhled sestavení spustí `pnpm preview`.

## Funkce a proces TO-BE

- Přehled počtů případů, rozdělení stavů a priorit a upozornění na překročené SLA.
- Zákaznický formulář, kontrola povinných polí, e-mailu a příloh; po validaci vytvoří případ s prioritou a termínem SLA.
- Evidence s filtrováním, vyhledáváním, seřazením od nejnovějších a detailním časovým přehledem.
- Formulář technického posouzení a nezávislá simulovaná kontrola licence/nákupu. Návrh rozhodnutí se odemkne až po obou kontrolách.
- Pravidla pro opravu, náhradní licenci, vrácení peněz a zamítnutí; potvrzení oprávněnou rolí.
- Záznam simulované operace, reference, českého oznámení a eskalace případu po termínu SLA.
- Demo případy reprezentují různé fáze. „Obnovit demo data“ zobrazí potvrzení před nahrazením místních dat.

Stavy jsou v češtině. Priorita se při přijetí odvozuje od kategorie; SLA je 2 dny pro vysokou a 5 dní pro normální prioritu. Žádost o doplnění je dostupným stavem v evidenci, ale zvláštní formulář ani odeslání zákaznické výzvy nejsou implementovány.

## Přílohy a simulace

Povinné je alespoň jedno potvrzení nákupu. Povoleny jsou PDF, PNG, JPG/JPEG, TXT a LOG, nejvýše 10 MB na soubor. V LocalStorage se ukládá jen název, typ a velikost; soubor se nenahrává a jeho obsah nelze později otevřít. Prohlížeč omezuje výběr na deklarované přípony, aplikace kontroluje MIME typ a limit velikosti.

Ověření licence je lokální deterministická ukázka: ID obsahující `0000` vyvolá stav „Licence nenalezena“, ostatní ID vrátí ukázkové ověření. Nejde o kontrolu skutečného nákupu ani vlastnictví. ID `LIC-0000-XX` v demo datech slouží k předvedení chyby. Refundace, náhradní licence i doručení oznámení jsou simulované a nemají externí účinek.

LocalStorage je specifické pro prohlížeč a zařízení. Demo data lze resetovat tlačítkem v nabídce; reset nahrazuje uložený obsah až po potvrzení. Pro test překročení SLA použijte tlačítko „Simulovat SLA“ v detailu nebo v ruční kontrole.

## Doporučený ruční test

1. Obnovte demo data a otevřete nový formulář. Odešlete prázdný formulář: zobrazuje se přehled chyb a případ nevznikne.
2. Vyplňte údaje, přiložte potvrzení nákupu a odešlete. Nový případ se objeví v evidenci i po obnovení stránky.
3. V detailu případu vyplňte technické posouzení a spusťte ověření licence. Návrh před dokončením obou kontrol není dostupný.
4. Vygenerujte návrh, potvrďte simulovanou operaci a zkontrolujte konečný stav, historii a oznámení.
5. U případu s ID `LIC-0000-XX` ověřte, že neúspěšná licence vede k ruční kontrole a blokuje rozhodnutí. Simulujte překročení SLA a uložte důvod a další krok.

## GitHub Pages

Repozitář se v konfiguraci očekává pod názvem `reklamace-licenci`. Skript workflow sestaví projekt s odpovídající cestou `/reklamace-licenci/`. Pokud repo pojmenujete jinak, upravte `base` ve `vite.config.js` a proměnnou `GITHUB_PAGES` v `.github/workflows/pages.yml`. V GitHubu vyberte **Settings → Pages → Build and deployment → GitHub Actions**. Po pushi do větve `main` workflow sestaví a nasadí statické soubory.

Publikování z této lokální kopie (po vytvoření prázdného repozitáře na GitHubu):

```bash
git init
git add .
git commit -m "První verze prototypu reklamací"
git branch -M main
git remote add origin https://github.com/<uživatel>/reklamace-licenci.git
git push -u origin main
```

## Rozdíly a omezení vůči TO-BE

Jedná se o frontendový prototyp. Ověření, operace a oznámení jsou simulované; není připojen e-mail, platební systém, správce licencí, autentizace ani backend. Role jsou reprezentovány přednastavenými údaji a nejsou zabezpečené. Přílohy se neukládají. Překročení SLA se kontroluje při vykreslení a lze ho předvést simulátorem, bez běžící plánovací služby. Větev doplnění údajů nemá zákaznický portál ani e-mailovou integraci. Obnova dema vrací počáteční případy.

## Autoři

- Artem Antonenko
- Ihor Dzhenzherov
