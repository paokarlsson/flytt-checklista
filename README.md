# Checklista för flyttstädning

En checklista för flyttstädning att bocka av i mobilen eller skriva ut. Den
täcker alla rum, kök, badrum och övriga utrymmen, och har en egen del för det
som tillkommer när man flyttar från villa eller radhus.

## Använda

- Tryck på en punkt för att bocka av den (eller mellanslag/Enter med
  tangentbordet). Avbockade punkter flyttas överst i sin lista och stryks över.
- Bockarna sparas i webbläsaren (`localStorage`, nyckeln `flytt-checklista-v1`).
- **Ladda ner PDF** ger en färdig A4-version med tomma rutor att bocka i med
  penna. Skriver man ut sidan direkt blir det samma layout, med alla punkter i
  ursprunglig ordning.

## Köra lokalt

Sidan är statisk och har inget byggsteg. Servera mappen `sida/`:

```sh
python3 -m http.server 8000 -d sida   # http://localhost:8000
```

Det går också att öppna `sida/index.html` direkt, men då registreras ingen
service worker.

## PDF:en

`sida/checklista-flyttstadning.pdf` skapas från `sida/index.html` och är
incheckad. Skapa om den efter ändringar i listan:

```sh
npm run pdf
```

Skriptet installerar Playwright tillfälligt (`--no-save`) och skriver ut sidan
till A4 med sidnummer i sidfoten (`verktyg/skapa-pdf.mjs`). Saknas Playwrights
egen webbläsare går det att peka ut en Chrome med `CHROME_PATH=/sökväg/till/chrome`.

## Publicering

`.github/workflows/pages.yml` publicerar mappen `sida/` på GitHub Pages vid push
till `main` när något under `sida/` eller själva workflowen har ändrats. Den kan
också köras för hand (*workflow_dispatch*). Sidan hamnar under
`https://<användare>.github.io/flytt-checklista/`. Aktivera en gång under
*Settings → Pages → Source: GitHub Actions*.

## Filer

- `sida/index.html`: hela checklistan med stil och skript
- `sida/checklista-flyttstadning.pdf`: utskriftsversionen
- `sida/assets/fonts/`: typsnittet Outfit (SIL Open Font License, `OFL-Outfit.txt`)
- `sida/icons/`, `sida/manifest.webmanifest`, `sida/sw.js`: det som gör sidan installerbar
- `verktyg/skapa-pdf.mjs`: skapar PDF:en

## Installerbar webbapp

Checklistan går att installera på hemskärmen. Ikonen ligger i `sida/icons/`
(SVG, maskerbar variant och PNG), och `sida/manifest.webmanifest` beskriver
appen. Service workern `sida/sw.js` hämtar alltid från nätet först och faller
tillbaka på cachen utan nät, så sidan går att öppna offline efter första
besöket. Den förcachar sidan, typsnitten, manifestet och ikonerna. Höj
cachenamnet (`CACHE` i `sw.js`) när förcachelistan ändras.
