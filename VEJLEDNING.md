# Karate Regelquiz – fra mappe til Android-app

Mappen indeholder:

- `index.html` – selve quizzen
- `manifest.webmanifest` – appens navn, ikon og farver
- `sw.js` – får appen til at virke uden internet
- `icons/` – app-ikoner

## Trin 1: Læg appen online (gratis med GitHub Pages)

1. Opret en gratis konto på github.com.
2. Tryk **New repository**, kald det fx `regelquiz`, vælg **Public** og tryk **Create repository**.
3. Tryk **uploading an existing file**, og træk ALT indholdet af mappen ind (også mappen `icons`). Tryk **Commit changes**.
4. Gå til **Settings → Pages**. Under *Branch* vælger du `main` og `/ (root)` og trykker **Save**.
5. Efter et par minutter ligger appen på `https://DITBRUGERNAVN.github.io/regelquiz/`.

Allerede nu kan alle åbne adressen i Chrome på Android og vælge **Installer app** / **Føj til startskærm**.

## Trin 2: Lav Android-appen med PWABuilder

1. Gå til pwabuilder.com og indsæt adressen fra trin 1.
2. Tryk **Package For Stores** og vælg **Android**.
3. Tryk **Generate** og download zip-filen.

Zip-filen indeholder:

- en `.apk`-fil, som kan installeres direkte på telefoner
- en `.aab`-fil til Google Play
- en signeringsnøgle (`signing.keystore`) og en tekstfil med adgangskoderne

**Gem nøglen og adgangskoderne et sikkert sted.** Uden dem kan du aldrig opdatere appen i Google Play.

## Trin 3a: Installer direkte på telefoner (uden Google Play)

Send `.apk`-filen til telefonen og åbn den. Android spørger, om du vil tillade installation fra ukendte kilder – sig ja for den app, du åbner filen med.

## Trin 3b: Udgiv i Google Play

1. Opret en udviklerkonto på play.google.com/console (engangsgebyr).
2. Opret en ny app og upload `.aab`-filen.
3. PWABuilder giver også en fil, `assetlinks.json`. Den skal ligge på `https://DITBRUGERNAVN.github.io/.well-known/assetlinks.json`. Gør den ikke det, virker appen stadig, men der vises en lille adresselinje øverst. PWABuilders egen vejledning (følger med i zip-filen) forklarer, hvordan den lægges op.

## Når du retter i spørgsmålene

1. Ret i `index.html` og upload den nye fil til GitHub.
2. Ret `regelquiz-v1` til `regelquiz-v2` (osv.) i `sw.js`, så telefonerne henter den nye udgave.

Appen i Google Play behøver ikke opdateres – den henter selv indholdet fra din GitHub-side.
