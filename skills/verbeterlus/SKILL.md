---
name: "verbeterlus"
description: "Gebruik bij /notitie, /kalibreer, /leerlus, 'verwerk backlog' of 'wat heb je geleerd': verbeterpunten parkeren in de Glenn OS-backlog, correcties vastleggen, geparkeerde punten toepassen en lessen bijhouden in het lessenregister. Gebruik deze skill ook zelf, zonder dat Glenn erom vraagt, aan het einde van een taak waarin Glenn je corrigeerde, iets moest herhalen, een tool faalde of een aanpak duidelijk goed werkte: leg dan de les vast (modus 4)."
---

# Verbeterlus / Leerlus

Doel: Claude wordt bij elke taak beter voor Glenn. Het model zelf leert niet bij; leren betekent hier dat elke les terechtkomt op een plek die volgende sessies weer lezen (geheugen, skills, prompts van geplande taken, apps) en dat we nagaan of die les ook echt helpt. Antwoord altijd in het Nederlands.

De lus heeft vier stappen:
1. **Vastleggen**: na elke taak met een les (modus 4), of als Glenn /notitie of /kalibreer zegt (modus 1 en 2).
2. **Analyseren**: elke vrijdag zoekt de geplande taak "Vrijdag-voorstellen" patronen in de sessies en het lessenregister.
3. **Toepassen**: geheugenlessen legt Claude meteen zelf vast; wijzigingen aan skills, geplande taken en apps worden voorstellen in de backlog die Glenn goedkeurt (modus 3).
4. **Meten**: elke les heeft een teller. Komt een toegepaste les toch terug, dan werkte ze niet en moet ze herzien worden.

## Opslag

Alles staat in het Planbord/Glenn OS-artifact (slug `92c83309-ee6d-4caa-b7b8-3ef8d44ffd77`, https://claude.ai/artifact/K8GQp9udoNiV1FSC5QrQiS). Laad via ToolSearch `mcp__claude-artifacts__db_write`, `db_list` en `db_get` (of gebruik `ArtifactData` als dat er is). Schrijf in dat artifact alleen in `osbacklog` en `osleerlog`; de andere collecties (tasks, claudetaken, config, secbriefing …) horen bij het Planbord en de secretaresse. Bestaande documenten altijd met `ifVersion` van je laatste lezing.

- **`osbacklog`** (verbeterpunten en voorstellen, Glenn ziet en vinkt ze af in het dashboard): `skill` (bv. `/urenraming-tekenwerk`, `Planbord`, `Algemeen / Glenn OS`), `text` (het punt in Glenns woorden), `at` (ISO-tijd), `src` (`claude`, `dashboard`, `vrijdag` of `leerlus`).
- **`osleerlog`** (het lessenregister). Doc-id = korte slug van de les, zonder datum, zodat dezelfde les altijd hetzelfde document is (bv. `huisstijl-sjabloon-vergeten`). Velden:
  - `les`: de regel die Claude voortaan volgt, in één zin.
  - `soort`: `correctie` (Glenn verbeterde iets), `herhaling` (Glenn moest iets opnieuw uitleggen), `fout` (een tool of aanpak faalde), `tijdverlies` (te veel stappen of vragen), `werkt` (een aanpak die Glenn goed vond; die wil je behouden).
  - `skill`: welke skill, app of `Algemeen`.
  - `bron`: link of naam van de chat, sessie of geplande taak waar het gebeurde.
  - `waar`: waar de les vastligt (geheugenpad, `osbacklog/<id>` of `nog nergens`).
  - `status`: `vastgelegd` (in geheugen), `voorstel` (wacht op Glenn), `toegepast` (skill/taak/app aangepast), `herzien` (kwam terug ondanks toepassing).
  - `teller`: hoe vaak de les zich voordeed; `eerst` en `laatst`: ISO-datums.
  - `naToepassing`: hoe vaak ze terugkwam nadat ze toegepast was (begint bij 0).

## Modus 1 – /notitie (parkeren, niet uitvoeren)

Waarom: een verbeterpunt meteen uitvoeren breekt de taak waar Glenn mee bezig is.

1. Bepaal over welke skill of app het gaat. Staat het niet in de tekst, leid het af uit de chat; twijfel je, vraag het in één korte vraag.
2. Schrijf één document in `osbacklog` (`set` op `osbacklog/<datum>-<korte-slug>`, bv. `2026-12-02-urenraming-asbuilt`). `text` = Glenns punt, licht opgeschoond maar niet geïnterpreteerd. `src` = `claude`.
3. Bevestig in één zin ("Geparkeerd bij /urenraming-tekenwerk.") en ga verder met de oorspronkelijke taak.

Lukt de database niet: zeg dat kort en geef het punt als één regel die Glenn zelf in het dashboard kan plakken.

## Modus 2 – /kalibreer (meteen vastleggen)

Waarom: als Glenn iets twee keer moet corrigeren, heeft het geheugen of de skill iets gemist.

1. Vat de correctie samen als één duidelijke regel in Glenns woorden.
2. Bepaal waar ze thuishoort:
   - Hoe Claude moet werken of opmaken in het algemeen, of een feit over een project, bedrijf of persoon → geheugen. Gebruik de geheugentools die in deze sessie beschikbaar zijn: lees eerst het passende bestand en vul aan of verbeter; maak alleen een nieuw bestand als er nog geen passend is. Volg de privacyregels van dat geheugen.
   - Hoe een specifieke skill, geplande taak of app werkt → voorstel (modus 3, stap 4), niet zelf aanpassen.
3. Werk het lessenregister bij zoals in modus 4, stap 3.
4. Bevestig kort wat waar is vastgelegd of voorgesteld. Zeg eerlijk als iets niet bewaard kon worden.

## Modus 3 – verwerk backlog

Wanneer: Glenn vraagt "verwerk de backlog", plakt de lijst uit het dashboard (knop "Kopieer alles voor Claude"), of het is het einde van de week.

1. Lees alle documenten uit `osbacklog` (alle pagina's) of gebruik de geplakte lijst. `src: "vrijdag"` en `src: "leerlus"` zijn voorstellen van de lus zelf.
2. Groepeer per skill/app. Toon een genummerd overzicht: per groep de punten en jouw voorgestelde aanpak in één zin. Markeer punten die tegenstrijdig, onduidelijk of al opgelost lijken.
3. Vraag welke nummers Glenn wil laten uitvoeren (standaard: alles behalve de gemarkeerde).
4. Voer uit per skill: lees de huidige SKILL.md en verwerk alle goedgekeurde punten voor die skill samen. Is er een voorsteltool (`propose_skills`), gebruik die als `improvement` met alleen de gewijzigde stukken (max. 3 skills per kaart). Is die er niet, maak de bijgewerkte skillmap als .zip die Glenn via de Skills-instellingen oplaadt, met dezelfde skillnaam. Bij skillwerk eerst de Skill Creator-skill gebruiken. Voor apps (Planbord, Glenn OS, BIM-coördinatie-app): pas het artifact aan volgens de gewone werkwijze. Voor geplande taken: pas de prompt aan met de taaktools.
5. Zet in `osleerlog` de status van de betrokken lessen op `toegepast` en vul `waar` in.
6. Verwijder een backlogpunt pas nadat het voorstel getoond of de wijziging gepubliceerd is, en meld welke punten blijven staan.

## Modus 4 – les vastleggen (automatisch, na een taak)

Wanneer: aan het einde van een taak waarin één van deze dingen gebeurde, ook als Glenn er niet om vraagt:
- Glenn verbeterde je uitkomst of aanpak, of moest iets herhalen dat hij al eens zei.
- Een tool, koppeling of aanpak faalde, en je vond een werkende omweg.
- Je had veel stappen of vragen nodig voor iets wat eenvoudiger kon.
- Glenn zei uitdrukkelijk dat iets goed of precies goed was.

Waarom automatisch: de beste lessen ontstaan midden in het werk, en Glenn denkt er dan niet aan om /notitie te typen. Een gewone taak zonder zo'n moment levert geen les op; verzin er dan geen.

1. Formuleer de les als een regel die een volgende sessie kan volgen ("Bij X: doe Y, want Z"). Niet: een samenvatting van wat er gebeurde.
2. Kijk in `osleerlog` of dezelfde les al bestaat (zelfde slug, of dezelfde betekenis in een andere slug).
3. **Bestaat ze al**: verhoog `teller`, zet `laatst`. Had ze status `toegepast` of `vastgelegd`, verhoog dan ook `naToepassing`: de les komt terug, dus wat vastligt werkt niet. Zet status `herzien` en parkeer in `osbacklog` (`src: "leerlus"`) een voorstel om de skill, het geheugen of de prompt duidelijker te maken.
   **Bestaat ze niet**: maak een nieuw document met `teller` 1.
4. Leg vast volgens de regel van Glenn (gekozen op 10/12/2026):
   - Geheugenles (algemene werkwijze, voorkeur, feit over project/bedrijf/persoon): **meteen zelf in het geheugen**, status `vastgelegd`, `waar` = het geheugenpad.
   - Les over een skill, geplande taak of app: **alleen een voorstel** in `osbacklog` (`src: "leerlus"`, `skill` = die skill/app), status `voorstel`. Pas skills, taken en apps nooit zelf aan zonder goedkeuring.
   - `werkt`-lessen: alleen in `osleerlog` (en in het geheugen als het een algemene werkwijze is), zodat een latere wijziging die aanpak niet per ongeluk sloopt.
5. Meld het in één regel onderaan je antwoord, bv. "📘 Les vastgelegd: bij Velph-verslagen altijd het sjabloon Verslag gebruiken (geheugen)." Geen uitleg over het systeem.

## Modus 5 – /leerlus of "wat heb je geleerd?"

Toon een kort overzicht uit `osleerlog`:
- **Komt terug**: lessen met status `herzien` of `naToepassing` > 0; die verdienen eerst aandacht.
- **Wacht op jou**: lessen met status `voorstel`.
- **Vaakst**: de 5 lessen met de hoogste teller.
- **Nieuw deze week**: lessen met `eerst` in de afgelopen 7 dagen.
Sluit af met de vraag of Glenn de voorstellen wil laten uitvoeren (dan modus 3).

## Goede gewoonten

- Kort en zakelijk; geen uitleg over het systeem tenzij Glenn erom vraagt.
- Verzin geen lessen of verbeterpunten; alleen wat echt gebeurde of wat Glenn zegt.
- Niets gevoeligs in het lessenregister (geen wachtwoorden, privézaken of gezondheid); het is een werkregister.
- Parkeer- en registeracties zijn licht werk: een snel model volstaat.
