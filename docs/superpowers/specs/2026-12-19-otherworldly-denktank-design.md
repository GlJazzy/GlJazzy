# Otherworldly Denktank — ontwerp

Datum: 19/12/2026 · Status: ontwerp, wacht op goedkeuring

## 1. Waarom

Glenn heeft ideeën op veel vlakken: engineering, BIM-modellering, BIM-coördinatie, AI, marketing, finance, brand development en persoonlijke dingen. Hij wil ze snel kunnen vastleggen, er met Claude eerlijk over nadenken en per idee beslissen: **laten vallen**, **verder uitwerken** of **prioritair**. In de Denktank wordt nog niets gebouwd. Een idee dat doorgaat, wordt een `.md`-bestand in de GlJazzy-repo, waar het in Claude Code Plan Mode verder wordt uitgewerkt.

## 2. Doelen, niet-doelen, anti-doelen

**Doelen**
- Een idee vastleggen in een paar seconden, getypt of ingesproken.
- Per idee kiezen welke experten oordelen.
- Een apart brainstormscherm per idee met live gesprek en een eerlijk oordeel volgens een vast raster.
- Beslissen met drie knoppen. De reden wordt altijd bewaard.
- Alles blijft opgeslagen, zodat je later verder kunt werken.
- Een `.md` met vaste structuur, te downloaden en op afroep in de repo te zetten.
- Nieuwe expertdomeinen later toevoegen zonder code te wijzigen.

**Niet-doelen (versie 1)**
- Niets bouwen of uitvoeren vanuit de Denktank.
- Geen koppeling met het Planbord / Glenn OS.
- Niet delen met anderen.
- Geen automatische synchronisatie naar de repo.

**Anti-doelen (dan is het mislukt, ook al werkt het)**
- Claude vindt elk idee "interessant". Het oordeel moet ook nee durven zeggen en het zwakste punt benoemen.
- Vastleggen voelt als werk, waardoor Glenn halve ideeën niet meer noteert.
- Een idee dat gevallen is, komt maanden later terug zonder dat iemand weet waarom het toen sneuvelde.

## 3. Randvoorwaarden

- Losse artifact, privé: alleen Glenn ziet ze. Ze wordt niet gedeeld en de databaseregels laten alleen de eigenaar lezen en schrijven.
- Stijl: thema **Otherworldly-donker** uit `velph-designsysteem-html` (nachtblauw #262B3E, goud #E6C77B als enig accent, titels in Cormorant Garamond italic in kleine letters, labels in Josefin Sans, tekst in Inter). Naam in de kop: "otherworldly denktank".
- Capabilities: `db` (opslag), `sample` (Claude denkt mee), `dictation` (inspreken), `downloads` (`.md`), `user` (alleen als `db` dat nodig heeft).
- Inspreken werkt in een Chromium-browsertab en in de Claude-desktopapp. In de gsm-app van Claude is het niet beschikbaar. Daar verbergen we de microfoon en blijft de dicteerknop van het gsm-toetsenbord bruikbaar.
- Elke analyse gaat van Glenns Claude-verbruik af. Daarom start ze alleen op zijn klik en nooit vanzelf.
- Voor gesprek en oordeel wordt nooit het `quick`-model gebruikt.

## 4. Aanpak naar de repo (gekozen: A)

| | Aanpak | Afweging |
|---|---|---|
| **A (gekozen)** | Op afroep in Claude Code: Glenn plakt een zin, Claude leest het idee uit de database en schrijft `denktank/…md`, daarna Plan Mode | alleen wat echt verder gaat komt in de repo; één zin typen |
| B | Dagelijkse geplande taak die synchroniseert | altijd bij, maar extra taak, commits zonder vraag, dagelijks verbruik |
| C | Downloaden en zelf opladen | geen Claude nodig, maar handwerk dat snel vergeten wordt |

Glenn koos A, **met telkens een herinnering van de zin**: zodra een idee op "verder uitwerken" of "prioritair" staat, toont de Denktank de zin met een kopieerknop.

## 5. Schermen

### 5.1 Ideeënlijst (startscherm)
```
otherworldly denktank                         [Archief] [Experten]
DESIGNING THE INVISIBLE.
────────────────────────────────────────────────────────────────
[ Nieuw idee…                                         🎤 ] [+]
────────────────────────────────────────────────────────────────
● Revit-template automatisch laten controleren    nieuw     [Denk na →]
  ☑ BIM-modellering ☑ AI ☐ Engineering ☐ Marketing …
● LinkedIn-reeks over MEP-coördinatie             prioritair [Denk na →]
  ☐ … ☑ Marketing ☑ Brand development
```
- Eén regel per idee. Enter of [+] slaat op. 🎤 spreekt in en vult het veld.
- Onder elke regel de expert-vinkjes. Ze worden meteen opgeslagen.
- Statuslabel achter de regel: nieuw · in gesprek · verder uitwerken · prioritair.
- Volgorde: prioritair, verder uitwerken, in gesprek, nieuw; daarbinnen de nieuwste eerst.
- Tekst van een regel aanpassen kan ter plaatse.
- "Laten vallen" verdwijnt uit de lijst en staat in het Archief.

### 5.2 Denkruimte (per idee, eigen scherm)
```
← terug                     Revit-template automatisch laten controleren
Experten: BIM-modellering · AI                      Status: in gesprek
┌ Oordeel ──────────────────────────────────────────────────────┐
│ Impact ●●●●○  Inspanning ●●●○○  Risico ●●○○○                  │
│ Past bij: Velph/Climagroup ●●●●○  Otherworldly ●●●○○           │
│ Waarom nu: …   Zwakste punt: …                                │
│ Per expert: BIM-modellering: …  AI: …                         │
│ Eindadvies: verder uitwerken (met reden)                      │
└───────────────────────────────────────────────────────────────┘
Gesprek
  Claude: Wie gaat dit gebruiken: jij alleen of het hele team? …
  Jij:    …
[ Typ of spreek in…                                    🎤 ] [Stuur]
☐ Zoek op het web voor dit antwoord
[Oordeel (opnieuw) maken]
Beslissing:  [Laten vallen]  [Verder uitwerken]  [Prioritair]
Reden: [ …verplicht… ]
── na beslissing "verder"/"prioritair" ──
Plak in Claude Code (GlJazzy):  "…zin…"  [Kopieer]   [Download .md]
```
- **Oordeel maken**: één Claude-oproep met het idee, de gekozen expertprofielen, het gesprek tot nu en het raster. Antwoord als JSON (scores 1–5, korte teksten, eindadvies). Het laatste oordeel wordt bewaard, het vorige blijft in de geschiedenis.
- **Gesprek**: Claude stelt per beurt één kritische vraag of reageert eerlijk, in de rol van de gekozen experten. De denkwijze is die van de skill `grill-me`: doorvragen, zwakke plekken benoemen. Het volledige gesprek wordt elke keer meegestuurd (Claude onthoudt zelf niets) en elk bericht wordt bewaard.
- **Web zoeken**: vinkje per bericht, standaard uit. Bronnen verschijnen als links onder het antwoord. Privégegevens gaan niet mee in zoekopdrachten.
- **Beslissen**: drie knoppen. Een reden is verplicht, maar Claude kan ze voorstellen uit het oordeel. Glenn kan de beslissing later wijzigen. Elke wijziging komt met datum in de beslissingsgeschiedenis.
- **Geen expert aangevinkt**: Claude oordeelt dan als kritische generalist en zegt welke experten het zou aanraden (keuze van Claude).
- **Experten wijzigen**: kan hier ook. Een nieuw oordeel moet Glenn zelf opnieuw vragen.

### 5.3 Archief
Ideeën die gevallen zijn, met de reden en de datum. Een knop "terughalen" zet de status weer op "in gesprek". Er is ook een zoekveld.

### 5.4 Experten beheren
- Lijst van profielen: naam, domein, korte beschrijving (waar let deze expert op, welke valkuilen kent die). Toevoegen, aanpassen, uitzetten.
- Startprofielen: Engineering (HVAC/MEP), BIM-modellering, BIM-coördinatie, AI, Marketing, Finance, Brand development, Persoonlijk.
- De startprofielen worden na publicatie in de database gezet en staan niet vast in de code.

## 6. Beoordelingsraster

| Criterium | Schaal | Betekenis |
|---|---|---|
| Impact | 1–5 | wat levert het op als het lukt |
| Inspanning | 1–5 | tijd, geld en kennis die nodig zijn (5 = veel) |
| Risico | 1–5 | kans dat het mislukt of schade doet |
| Past bij Velph/Climagroup | 1–5 of n.v.t. | aansluiting bij het werk |
| Past bij Otherworldly | 1–5 of n.v.t. | aansluiting bij Glenns eigen merk |
| Waarom nu | tekst | wat er nu speelt, of waarom het kan wachten |
| Zwakste punt | tekst | verplicht, nooit leeg |
| Per expert | tekst | één alinea per gekozen expert |
| Eindadvies | laten vallen / verder uitwerken / prioritair | met reden |

Opdracht aan Claude: eerlijk en concreet. Een middelmatig idee wordt ook middelmatig genoemd. Geen complimenten zonder inhoud.

## 7. Opslag (db)

| Pad | Inhoud |
|---|---|
| `ideeen/{id}` | tekst, experten (lijst van sleutels), status, aangemaakt, bijgewerkt, oordeel (laatste), beslissingen (lijst: status, reden, datum), mdSlug |
| `ideeen/{id}/berichten/{berichtId}` | rol (glenn/claude), tekst, bronnen, tijdstip |
| `ideeen/{id}/oordelen/{oordeelId}` | eerdere oordelen |
| `experten/{sleutel}` | naam, beschrijving, actief, volgorde |

Regels: lezen en schrijven alleen door de eigenaar. Elk idee is een eigen document, zodat het nooit een groeiend lijstdocument wordt. Bij een lege database worden geen startgegevens geschreven.

## 8. Het `.md`-bestand

Naam: `denktank/JJJJ-MM-DD-<korte-titel>.md` (datum van export).

```markdown
---
titel: …
status: prioritair | verder uitwerken
experten: [BIM-modellering, AI]
denktank-id: …
geëxporteerd: 2026-12-19
---
# <titel>
## Het idee
## Probleem dat het oplost
## Doel
## Wat het níet is
## Randvoorwaarden
## Oordeel (raster + per expert)
## Beslissing en reden
## Open vragen
## Voorgestelde eerste stap
## Samenvatting van het gesprek
```
Claude maakt de inhoud van de secties op basis van het gesprek (één oproep bij export). De download en de repo-versie gebruiken dezelfde tekst.

## 9. De zin voor Claude Code

Zichtbaar met kopieerknop zodra de status "verder uitwerken" of "prioritair" is:

> Haal Denktank-idee "<titel>" (id <id>) binnen uit de artifact Otherworldly Denktank (<link>), zet het als .md in denktank/ en start Plan Mode.

De link en de id staan erin, zodat elke nieuwe Claude Code-sessie het idee terugvindt (met `db_get` op de artifact) zonder extra skill. Claude schrijft het bestand op de werkbranch van die sessie.

## 10. Wat overblijft voor de bouwer

- Exacte prompts voor oordeel, gesprek, redenvoorstel en `.md`, binnen de regels hierboven.
- Foutafhandeling: geen toestemming voor Claude of dictee betekent dat de knop verborgen wordt en typen blijft werken; bij een rate limit een melding, nooit opnieuw in een lus; een time-out van 10 s bij het laden.
- Responsive opmaak voor gsm (de lijst moet goed werken op een smal scherm).
- UX-controle met `ui-ux-pro-max` en een test in de emulator vóór oplevering.

## 11. Later (niet in versie 1)

- Knop "naar planbord" bij prioritaire ideeën.
- Instructie in een CLAUDE.md of een kleine skill "idee-naar-plan", als de zin alleen niet volstaat.
- Lessen uit beslissingen naar de leerlus.
