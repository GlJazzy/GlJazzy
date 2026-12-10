---
name: "verbeterlus"
description: "Gebruik bij /notitie, /kalibreer of 'verwerk backlog': verbeterpunten voor skills en apps parkeren in de Glenn OS-backlog, belangrijke correcties vastleggen, of geparkeerde punten in één keer toepassen."
---

# Verbeterlus (notitie · kalibreer · verwerk backlog)

Doel: Glenns skills, apps en geheugen worden beter naarmate hij ze gebruikt, zonder dat hij midden in een taak de draad verliest. Dit is de "zelflerende" laag uit het ARMS-kader (skills en geheugen die zichzelf verbeteren). Antwoord altijd in het Nederlands.

De backlog leeft op de startpagina van **Glenn OS**, die in het Planbord-artifact zit (slug `92c83309-ee6d-4caa-b7b8-3ef8d44ffd77`, https://claude.ai/artifact/K8GQp9udoNiV1FSC5QrQiS), database-collectie `osbacklog`. Schrijf in dat artifact nooit in andere collecties (tasks, claudetaken, config … horen bij het Planbord). Elk document heeft: `skill` (bv. `/urenraming-tekenwerk`, `Planbord`, `Algemeen / Glenn OS`), `text` (het verbeterpunt in Glenns woorden), `at` (ISO-tijd), `src` (`claude` of `dashboard`). Glenn ziet en vinkt die punten ook af in het dashboard.

Laad de nodige tools via ToolSearch: `mcp__claude-artifacts__db_write`, `mcp__claude-artifacts__db_list`, `mcp__claude-artifacts__db_get`.

## Modus 1 – /notitie (parkeren, niet uitvoeren)

Waarom: een verbeterpunt meteen uitvoeren breekt de taak waar Glenn mee bezig is. Parkeren houdt de chat kort en goedkoop.

1. Bepaal over welke skill of app het gaat. Staat het niet in de tekst, leid het af uit de chat (de skill die net gebruikt werd); twijfel je, vraag het in één korte vraag.
2. Schrijf één document in `osbacklog` met `db_write` (`set` op `osbacklog/<korte-id>`; id = datum + korte slug, bv. `2026-12-02-urenraming-asbuilt`). `text` = Glenns punt, licht opgeschoond maar niet geïnterpreteerd. `src` = `claude`.
3. Bevestig in één zin ("Geparkeerd bij /urenraming-tekenwerk.") en ga verder met de oorspronkelijke taak. Voer het verbeterpunt niet uit.

Lukt de database niet: zeg dat kort en geef het punt als één regel die Glenn zelf in het dashboard kan plakken.

## Modus 2 – /kalibreer (meteen vastleggen)

Waarom: als Glenn iets twee keer moet corrigeren, heeft het geheugen of de skill iets gemist. Een belangrijke correctie mag niet van toeval afhangen.

1. Vat de correctie samen als één duidelijke regel in Glenns woorden.
2. Bepaal waar ze thuishoort:
   - Hoe Claude moet werken of opmaken in het algemeen → geheugen, `/preferences.md` (lees eerst, dan `memory_str_replace` of `memory_append`).
   - Feit over een project, bedrijf of persoon → het passende geheugenbestand (`/areas/…`, `/people/…`, `/topics/…`).
   - Hoe een specifieke skill werkt → een skillwijziging (stap 3).
   Volg de privacyregels van het geheugen: niets bewaren wat daar niet mag.
3. Bij een skillwijziging: lees de huidige SKILL.md van die skill, stel de wijziging voor met `propose_skills` als `improvement` met `edits` (alleen de gewijzigde stukken). Skillbestanden op schijf zijn alleen-lezen; alleen de voorstelkaart bewaart echt.
4. Bevestig kort wat waar is vastgelegd of voorgesteld. Zeg eerlijk als iets niet bewaard kon worden.

## Modus 3 – verwerk backlog

Wanneer: Glenn vraagt "verwerk de backlog", plakt de lijst uit het dashboard (knop "Kopieer alles voor Claude"), of het is het einde van de week.

1. Lees alle documenten uit `osbacklog` (`db_list`, alle pagina's) of gebruik de geplakte lijst. Documenten met `src: "vrijdag"` zijn voorstellen van de routine Vrijdag-voorstellen.
2. Groepeer per skill/app. Toon een genummerd overzicht: per groep de punten en jouw voorgestelde aanpak in één zin. Markeer punten die tegenstrijdig, onduidelijk of al opgelost lijken.
3. Vraag welke nummers Glenn wil laten uitvoeren (standaard: alles behalve de gemarkeerde).
4. Voer uit per skill: lees de SKILL.md, verwerk alle goedgekeurde punten voor die skill samen in één `propose_skills`-voorstel (max. 3 skills per kaart; meer = volgende kaart). Voor apps (Planbord, Glenn OS, BIM-coördinatie-app): pas het artifact aan volgens de gewone werkwijze.
5. Verwijder een backlogpunt pas (`db_write` delete) nadat het voorstel getoond of de app-wijziging gepubliceerd is, en meld welke punten blijven staan.

## Goede gewoonten

- Kort en zakelijk; geen uitleg over het systeem tenzij Glenn erom vraagt.
- Eenvoudige parkeeracties zijn licht werk: een snel model volstaat.
- Verzin geen verbeterpunten; parkeer alleen wat Glenn zegt of duidelijk bedoelt.