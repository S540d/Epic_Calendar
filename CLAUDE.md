# Claude Code Instructions – Epic Calendar

## Project Overview

Epic Calendar – Interaktiver linearer Zeitstrahl von Urknall bis heute — zentrales Ziel ist ein Gefühl für echte Zeitdauern, daher bewusst **keine** logarithmische Skala.
Visualisiert historische Events, Erdzeitalter und Hochkulturen aus mehreren Kontinenten.

**Tech Stack:**

- React Native mit Expo SDK 57 (React 19, RN 0.86, New Architecture aktiv)
- TypeScript
- @shopify/react-native-skia (Canvas-Rendering der Zeitachse)
- react-native-reanimated 4.x (Animationen)
- react-native-gesture-handler (Pinch/Pan)
- @react-native-async-storage/async-storage (Persistenz)
- i18next / react-i18next (DE/EN)
- Web-Deploy via GitHub Pages (`/Epic_Calendar` base URL)

## Workflow & Git Management

### Branch-Strategie

**IMPORTANT: Apply these rules to ALL changes unless explicitly overridden:**

1. **Always create a PR** – auch für kleine Änderungen
2. **Work on `testing` branch** – niemals direkt auf main committen
3. **Branch-Sync** – vor Arbeit auf testing sicherstellen:
   - `testing` ≥ `main` (gleicher Commit oder neuer)

**Workflow:**

```
git checkout testing
git pull origin testing
git merge origin/main  (falls nötig)

git checkout -b feature/issue-XXX

# ... Änderungen ...

gh pr create --base testing --title "Fix #XXX: ..." --body "..."
```

### Pull Request Requirements

- Titel: Issue-Nummer referenzieren (z.B. "Fix #28: Standardisierung")
- Target: **immer `testing`** (nicht main)
- CI muss grün sein vor Merge
- Merge Feature→testing: `gh pr merge <nr> --squash --delete-branch`
  - **Squash nur hier** (Feature-Branch wird verworfen → kompakte Historie).
- Merge testing→main: `gh pr merge <nr> --merge` (echter Merge-Commit, **kein Squash**, kein `--delete-branch`) + `--admin`
  - **Kein Squash zwischen zwei langlebigen Branches:** Squash erzeugt auf `main` einen neuen Commit ohne `testing` als Vorfahr → die Branches teilen keine Historie mehr und jeder Folge-Sync produziert dieselben Konflikte (Divergenz). Ein Merge-Commit hält `testing`-Commits als Vorfahren von `main`.
  - Danach: `main` → `testing` zurückführen (`gh pr merge --merge` oder Fast-Forward), damit `testing` ≥ `main` bleibt.

---

## Development Guidelines

### Code Style

- TypeScript mit strikter Typisierung
- Skia-Rendering: Koordinaten linear über `yearToT`/`ppu` berechnen (Modell B, #93)
- LOD-Bänder (Level of Detail): Granularität abhängig vom Zoom-Level
- Keine hardcodierten Texte – immer i18n (`useTranslation`)

### Besonderheiten der Zeitachse

- Zeitskala (linear, Identity): `yearToT(year)` / `tToYear(t)` aus `@/timeline/scale`
- LOD-Bänder steuern welche Events bei welchem Zoom sichtbar sind (ppu-Schwellen: `2e-6` / `5e-4` / `0.02` / `2` → Level 0–4)
- `culling.ts`: filtert Events außerhalb des Viewports; `computeLaneData` akzeptiert optionales `eventIndex?` für O(hits+log n)-Queries sowie `maxImportanceRank?` (Detailgrad-Filter) und liefert zusätzlich `connectorsByLane`. `assignTracks` ist lineage-aware (gleiche `lineageId` bevorzugt dieselbe Zeile); `computeLineageConnectors(events, trackMap)` baut die Verbindungslinien zwischen aufeinanderfolgenden Lineage-Events. `buildStableTracksByLane(lanes, continent, maxImportanceRank, eventIndex)` berechnet Tracks einmal viewport-unabhängig über die volle gefilterte Kategorie (siehe #146 B1 unten); wird optional als `stableTracksByLane` an `computeLaneData` übergeben.
- `eventIndex.ts`: `EventIndex`-Klasse — Kategorie-partitioniert, startYear-sortiert; `buildEventIndex(events)` + `queryVisible(query)` (Binärsuche) + `getFilteredCategory({category, continent, maxImportanceRank})` (alle Events einer Kategorie ohne Zeitraum-/Zoom-Filter, Basis für `buildStableTracksByLane`); in `TimelineView` verdrahtet via `computeLaneData`
- `formatYear.ts`: **einzige Quelle für Event-/Screen-Jahreszahlen** — `formatEventYear(year, t)` formatiert Jahreszahlen (v. Chr., Mio., Mrd.). Ab **100.000** (nicht erst ab 1 Mio.) wird als „Mio." mit einer Nachkommastelle formatiert, um Scheingenauigkeit wie „555,596 v. Chr." zu vermeiden (`0,6 Mio. v. Chr.`); darunter weiterhin Tausender-Trennzeichen ohne Nachkommastelle. Genutzt u. a. von `EpochOverviewScreen.formatYearLabel` (Wrapper mit zusätzlichem `year >= 2020 → "heute"`-Fall) — **nicht** erneut duplizieren, sondern delegieren. Ausnahme: `TimeAxis.formatYear` bleibt bewusst eine eigene, kompaktere Implementierung (eigene `axis.*`-i18n-Keys, andere Schwellenwerte) für schmale Tick-Labels (`TICK_LABEL_WIDTH = 90px`) — das ist keine zu bereinigende Redundanz.
- `search.ts` (#146 A): `searchEvents(events, query)` — Präfix-/Substring-Suche über `title`/`culture`/`tags`, diakritik- und case-insensitiv, Score-basiertes Ranking (exakter Titel-Match zuerst). `parseYearQuery(query)` erkennt reine Jahreszahl-Eingaben (`"500"`, `"-500"`, `"500 v. Chr."`, `"3 Mio v. Chr."`) und liefert das Jahr oder `null`.
- `lod.ts`: Level-of-Detail-Berechnung, exportiert `T_MIN`, `T_MAX`, `FULL_T_SPAN`; `PRESENT_RIGHT_BUFFER_YEARS = 200` + `clampOffsetX()` begrenzen Scroll nach rechts
- `scale.ts`: `yearToT`, `tToYear`, `pixelToYear`, `viewportYearRange`
- `epoch.ts`: **einzige Epochen-Quelle** — `NavigationEpoch`-Typ (inkl. `color`) + `NAVIGATION_EPOCHS`-Baum (kosmische Frühzeit → Neuzeit, 6 Wurzeln / 20 Knoten / 3 Ebenen). Helfer: `flattenEpochs()`, `epochsAtDepth(d)` / `epochsAtDepthCached(d)` (Baum auf Ebene `d` geschnitten mit Fill-Semantik → 6/10/16 Segmente, lückenlos), `epochBandDepth(spanYears)` (Bandtiefe aus sichtbarer Spanne), `epochPathAt(year)` (Vorfahrenkette) und `epochPathForViewport(start, end)` (Breadcrumb-Pfad mit `MIN_CRUMB_COVERAGE`-Guard). Ranges sind **rechts halboffen** (Jahr 1500 = Neuzeit), Ausnahme: die rechte Kante am Ende des Baums ist geschlossen, damit `PRESENT_YEAR` in `contemporary` fällt.
- **MAX_EVENTS_PER_LANE = 15** (vorher 40, #254) (in `timelineRenderShared.ts`) – Skia-Loop, Hit-Test und Label-Overlay sind alle auf diesen Wert gecappt. Überschuss erscheint als Cluster-Badge. Einzige Kappungsquelle ist `computeLaneData` (`visibleByLane`/`tracksByLane` liefern dieselbe gekappte Menge); Renderer skippen bei `trackMap.get(ev.id) === undefined` statt auf Track 0 zu defaulten. Vorfalls-Details (#258, PR #260): lokale `docs/private/INCIDENTS.md`.
- **Lineare Skala (seit #93 Phase 2):** Die Zeitachse verwendet **viewport-lokal lineare** Abbildung (Modell B). `yearToT(year) = year` / `tToYear(t) = t` sind Identity-Funktionen; `pixelsPerUnit` = Pixel pro Jahr. LOD-Schwellen: 2e-6 / 5e-4 / 0.02 / 2 (ppu). Der Gesamtüberblick ist als `LandmarkTimeline` auf der Landing Page verfügbar.
- **Landing-Page-Zeitstrahl linear (`LandmarkTimeline`):** Die **Erdgeschichte ist linear** skaliert (`linearPos()`, konsistent zu Modell B der interaktiven Timeline) — von der Erdentstehung (`EARTH_FORMATION_YEAR = -4.6 Mrd.`) bis heute (`PRESENT_YEAR = 2026`). Der **Urknall** liegt außerhalb dieser Skala (würde die Erdgeschichte sonst zu einem Punkt stauchen) und wird als fixer Marker links neben der Erdentstehung platziert (`BIG_BANG_FRAC = 0.05`, Achsenbeginn `AXIS_START_FRAC = 0.2`). Urknall **und** Erdentstehung zeigen ihren **Zeitpunkt** (`formatEventYear`, via `SHOW_YEAR`-Set) und sind durch einen Achsenbruch (gestrichelte Prelude-Linie + `//`-Glyph) getrennt. **Nicht mehr logarithmisch** (kein `logPos`/`Math.log10` mehr). Kuratierte Landmarks (von links nach rechts): Urknall (außerhalb) → Erde entsteht → Erstes Leben (-3,8 Mrd.) → [Annotation: „Milliarden Jahre nur Mikroben"] → Erste Säugetiere (-225 Mio.) → Dinos (-252–66 Mio., als Balken) → Erste Hominide (-2,5 Mio.). Mondentstehung entfernt (auf linearer Skala redundant zur Erdentstehung).
- **Web-Renderer viewport-relativ (seit #115):** `TimelineCanvasWeb` rendert Balken wie Native: `x = (startYear − jsOffsetX) × ppu`. Kein `webCanvasWidth` (wäre Milliarden Pixel breit). Pan via RNGH `GestureDetector` + `wheel`-Event-Shim (Ctrl/⌘+Wheel = Zoom). `useTimelineViewport` hat keine Platform-Branches mehr — `withTiming` gilt für web und native gleich.
- **Lineage-Verbindungslinien (`lineageId` verdrahtet):** `assignTracks` hält nicht-überlappende Nachfolger derselben `lineageId` in einer Zeile; `computeLineageConnectors` erzeugt die Linien (`connectorsByLane`), die beide Renderer **unter** den Balken zeichnen (gedämpfte Kategoriefarbe, ~2 px).
- **Stabile Track-Zuordnung (#146 B1):** `TimelineView` berechnet `stableTracksByLane` per `useMemo` mit Deps `[lanes, continent, maxImportanceRank]` (NICHT `jsOffsetX`/`jsPixelsPerUnit`) und reicht sie an `computeLaneData` durch. Damit bleibt die Zeilennummer eines Events beim Pannen/Zoomen konstant — vorher lief `assignTracks` pro Frame über die viewport-gecappte Menge, wodurch Events zwischen Zeilen sprangen. `computeLaneData` remappt die im Viewport sichtbaren globalen Tracknummern zusätzlich dicht auf 0..k (Reihenfolge bleibt erhalten, nur Lücken kollabieren), sonst würden global weit auseinanderliegende Zeilen die Lane-Höhe explodieren lassen. Ohne `stableTracksByLane` fällt `computeLaneData` auf das alte Verhalten zurück (von bestehenden Tests genutzt).
- **Tier-Hierarchie für Zeilen-Ordnung (#70):** Optionales `tier`-Feld (`'epoche' | 'reich' | 'dynastie'`) im Schema; `TIER_RANK`/`tierRank()`-Helfer (epoche=0, reich=1, dynastie=2). `assignTracks` sortiert primär nach `tierRank` (via `byTierGlobalThenStart`), dann global-first, dann chronologisch — dadurch liegen `epoche`-Bänder oben, `reich` (Default bei fehlendem `tier`) in der Mitte, `dynastie` unten. Löst das Problem, dass langlaufende Reiche (Byzanz 330–1453) über zeitlich späteren Epochen-Phasen (Renaissance, Aufklärung) standen. 8 Epochen-Bänder in `europa.json` tragen `tier: 'epoche'`; `dynastie` ist vorbereitet, aber noch nicht bespielt. Kultur-Homogenität pro Zeile bleibt _innerhalb_ eines Tiers erhalten.
- **Kultur-getrennte Zeilen (#146 B2):** Zeilen in `assignTracks` sind strikt kultur-homogen: Jede automatisch vergebene Zeile hat einen Besitzer (`culture`-String oder `null` für neutrale Events), fremde Kulturen dürfen sie **nie** belegen — auch nicht als Platz-Fallback. Ein Event ohne freie eigene Zeile öffnet eine neue Zeile seiner Kultur, statt in eine fremde zu mischen. Lineage-Gruppen beanspruchen die Zeile ihrer Kultur (Span-Reservierung bleibt); Singletons werden global-first + chronologisch platziert, wodurch neue Zeilen von oben nach unten in Reihenfolge ihres ersten Events entstehen. Manuelle `track`-Overrides pinnen weiterhin exakte Zeilennummern (Besitzer = Kultur des ersten Events). Mehr Zeilen als beim rein geometrischen Packen — akzeptiert, da B1s Dense-Remapping die sichtbare Höhe begrenzt.
- **Kultur-/Länder-Filter innerhalb eines Kontinents (`culture`, Issue #163):** Erneutes Antippen des aktiven Kontinent-Tabs (`ContinentTabBar`s `onPressActive`) öffnet `CultureFilterModal` mit allen `culture`-Werten des Kontinents (`EventIndex.culturesForContinent`). Auswahl setzt `TimelineScreen`s `cultureFilter`-State, der als optionaler `culture`-Parameter durch `TimelineView` → `buildStableTracksByLane`/`computeLaneData` → `filterVisible`/`EventIndex.queryVisible`/`getFilteredCategory` gefädelt ist (analog zum bestehenden `continent`-Filter, gleiche Optionalitäts-Konvention). Aktiver Filter ist sichtbar über Punkt-Indikator am Kontinent-Tab plus Banner-Zeile über dem Zeitstrahl; wird bei Kontinentwechsel oder Such-Sprung automatisch zurückgesetzt (Kulturen sind kontinentgebunden). `globalEventIndex.ts` exportiert die einmalig gebaute `EventIndex`-Instanz jetzt geteilt zwischen `TimelineView` und `TimelineScreen` (vorher privat in `TimelineView`).
- **„Alle"-Kontinent-Tab (`ContinentFilter`, #226-Folge):** `ContinentTabBar` hat einen zusätzlichen `'all'`-Tab neben den echten Kontinenten und `global` — reines UI-/Filter-Auswahlwert, nie ein gültiger `TimelineEvent.continent` (`ContinentFilter = Continent | 'all'` in `src/data/schema.ts`, getrennt von `Continent`; `VALID_CONTINENTS`/`validateEvent` bleiben unverändert). `culling.ts`/`eventIndex.ts`s Kontinent-Gate (`if (!theme && continent !== 'all' && ev.continent !== 'global' && ...)`) behandelt `'all'` als Wildcard genau wie ein aktives Theme — zeigt alle Kontinente gleichzeitig. Notwendig geworden, weil `natur-wissenschaft.json` jetzt reale Kontinente statt Pauschal-`global` trägt (s. u.) und ohne „Alle" ein Event nur noch auf einem einzelnen Kontinent-Tab sichtbar wäre. `TimelineScreen`s `focusEvent`-Auto-Switch (Kontinent-Wechsel beim Sprung zu einem Event) überspringt den Wechsel, solange `continent === 'all'` — der Sprung-Ziel ist dort ohnehin schon sichtbar.
- **Reale Kontinent-Zuordnung für `natur-wissenschaft.json` (#226-Folge):** Vorher trugen alle 71 Events pauschal `continent: 'global'`, unabhängig davon, ob es einen singulären Ursprungsort gab (Euklid → Griechenland, Al-Chwarizmi → Bagdad, ENIAC → Philadelphia) oder nicht. 60 Events wurden auf ihren tatsächlichen Kontinent umgetaggt (Wirkungsort der Person/Institution); `global` bleibt für die verbleibenden 11 Events reserviert, die keinen sinnvollen Einzelort haben: WHO-/Vertrags-Erklärungen (`pocken-ausrottung`, `antarktis-ozonschutz`, `ipcc-klimabericht`), Pandemien mit explizit globaler Beschreibung (`covid19-pandemie`; `schwarzer-tod` dagegen → `europa`, die Beschreibung fokussiert explizit auf „ein Drittel der europäischen Bevölkerung"), multinationale Forschungskonsortien ohne dominanten Standort (`genomprojekt`, `crispr-genschere`, `erster-schwarzloch-foto`) sowie prähistorische Geo-Ereignisse (`chicxulub-impact`, `toba-superausbruch`, `holozaen-beginn`) — konsistent mit den bereits vorhandenen Impakt-Events in `erdzeitalter.json` (`geo-vredefort-impakt`, `geo-sudbury-impakt`, `geo-tunguska-ereignis`), die trotz bekanntem Ort ebenfalls `global` tragen, da politische Kontinent-Zuordnung auf geologischen Zeitskalen anachronistisch ist. Sowjetische Ereignisse (`sputnik-1`, `gagarin-first-human-space`) folgen der bestehenden App-Konvention, die UdSSR als Staat `europa` zuordnet (siehe `eu-nation-sowjetunion`).
- **Themen-Filter, kontinentübergreifend (`theme`, Issue #226, erster Umsetzungsschritt; Filterung/Vorbelegung in #236 nachgezogen):** Dritte Sektion im `FilterSheet` neben Kategorien/Kultur. `src/data/themes.ts` definiert ein **kontrolliertes Vokabular** (`Theme = {id, labelKey, descriptionKey, tagIds, parentId?}`, 6 kuratierte Top-Level-Themen: Völkerwanderungen & Besiedlung, Kolonialismus & Eroberung, Seefahrt & Entdeckungen, Demokratiebewegungen, Aufklärung & Wissenschaft, Kalter Krieg) statt Freitext — löst die in #226 offen gelassene Design-Frage 1. Jedes Theme mappt auf 1-2 bereits vorhandene `TimelineEvent.tags`-Werte, die schon kontinent-/kategorieübergreifend vergeben sind (z. B. `kolonialismus` deckt bereits alle 5 Kontinente ab) — kein neues Event-Feld, keine Content-Migration. `eventMatchesTheme(event, themeId)` prüft die Schnittmenge mit `event.tags`. Anders als der Kultur-Filter ist `theme` **nicht** kontinentgebunden (löst Design-Frage 2/3: reine Sichtbarkeits-Filterung wie der Kultur-Filter, kein Highlight-Modus) und bleibt beim Kontinentwechsel aktiv; ein Such-/Lernreise-Sprung (`focusEvent`) setzt ihn dagegen zurück, damit das Sprungziel nicht durch ein aktives Thema verdeckt bleibt. `theme` ist als optionaler Parameter durch `eventIndex.ts` (`IndexQuery`/`CategoryQuery`)/`culling.ts` (`VisibilityFilter`/`LaneDataInput`)/`TimelineView` gefädelt, exakt analog zum bestehenden `culture`-Parameter — **mit einer Ausnahme (#236):** Ist `theme` gesetzt, überspringen `EventIndex.queryVisible`/`getFilteredCategory` und `filterVisible` den Kontinent-Abgleich vollständig statt ihn mit `continent` zu UNDen, sonst wäre "nicht kontinentgebunden" nur für den Fortbestand des Filters beim Kontinentwechsel wahr gewesen, nicht für die tatsächlich sichtbare Ereignismenge. `TimelineScreen.applyThemeSelection` (gemeinsam genutzt vom Startseiten-Chip und dem `FilterSheet`) setzt `epochRange` auf die volle `startYear`/`endYear`-Spanne der Treffer, damit der Zeitstrahl direkt in einer Zoomstufe startet, die alle Treffer zeigt, und löscht einen evtl. aktiven Kultur-Filter (der sonst trotz des kontinentübergreifenden Themen-Designs einzelne Treffer verstecken könnte). Welche Kategorien sichtbar sind, wird **nicht** mehr in `persistedCategories` geschrieben, sondern in `TimelineScreen`s `activeCategories`-Memo live aus den Treffer-Events abgeleitet (`themeCategories`) — ein aktives Thema zeigt exakt seine eigenen Kategorien, ohne die gespeicherte Nutzerauswahl dauerhaft zu verändern; beim Deaktivieren erscheint automatisch wieder die vorherige Auswahl. `themes.test.ts` erzwingt pro Theme ≥3 Events (Kontinent-Diversität ist **kein** Guard mehr, s. u.); `i18n.test.ts` erzwingt Labels in DE+EN (gleiches Guard-Muster wie Epochen/Lernreisen). Abgegrenzt von Lernreisen (#171): eine Reise führt geordnet durch Stationen mit eigener UI, ein Thema filtert den frei zoom-/pan-baren Zeitstrahl ohne erzwungene Reihenfolge.
- **Themen-Hierarchie / Unterthemen (#226-Folge):** `Theme` hat ein optionales `parentId`; `THEMES` bleibt eine flache Liste, die Hierarchie ergibt sich rein über diese Referenz. Helper `topLevelThemes()` (nur Themen ohne `parentId`, für die Themen-Sektion auf der Landing Page, s. u.), `childrenOf(parentId)` (direkte Kinder, für `FilterSheet`s Baum-UI **und** die Landing-Page-Sektion) und `descendantTagIds(themeId)` (eigene `tagIds` + rekursiv alle Kinder-`tagIds`) — `eventMatchesTheme` nutzt `descendantTagIds`, sodass die Auswahl eines Elternthemas automatisch alle Unterthemen-Treffer mit-matcht, ohne Tags manuell zu duplizieren. Erste Charge: sechs Unterthemen unter `aufklaerung` (Mathematik, Medizin, Physik & Astronomie, Technologie, Pandemien, Klima), jeweils auf bereits vorhandene Tags in `natur-wissenschaft.json` gemappt — kein neuer Content nötig. Der Kontinent-Guard in `themes.test.ts` wurde deshalb entfernt: Themen sind bewusst kontinentunabhängig (globale Entwicklung, nicht Länder-Verteilung), viele Wissenschaftsthemen sind legitim fast ausschließlich `continent: 'global'` oder ein einzelner Kontinent getaggt.
- **„Erkunden" als zweite Sektion neben „Zeitreise" (Ablösung von `ExploreScreen`/`LearningJourneysScreen`/`ThemesScreen`):** Der frühere dreistufige Discovery-Flow (Landing Page → „Erkunden"-Karte → eigener Explore-Screen → je ein Vollbild-Screen für Lernreisen/Themen) war zu tief verschachtelt. `EpochOverviewScreen` zeigt jetzt genau zwei gleichrangige Sektionen — „Zeitreise" (unverändert) und „Erkunden" — mit **identischem Aufbau**: Überschrift, darunter Top-Level-Kacheln, von denen manche aufklappbar sind. „Erkunden"s Top-Level-Kacheln sind `lernreisen`/`themen`/`own-filter` (in dieser Reihenfolge, als flaches `TileNode[]` gebaut): „Lernreisen" und „Themen" sind reine Umschalter-Wrapper (`children` gesetzt, aber **kein** `onPress`) — Body-Tap klappt sie exakt wie „Menschheitsgeschichte" auf, aber ohne dessen Trailing-„→"-Sprungaktion, da `DiscoveryTile` den Trailing-Button nur rendert, wenn ein Knoten mit Kindern **auch** ein `onPress` hat (neu gegenüber der epochenspezifischen `EpochTile`, die immer einen Jump-Handler hat). Aufgeklappt enthält „Lernreisen" alle `LEARNING_JOURNEYS` (flach, Blätter, Tap startet direkt), „Themen" alle `topLevelThemes()` (die selbst wieder `childrenOf()`-Kinder haben können, z. B. „Aufklärung & Wissenschaft" → seine 6 Unterthemen, geht in `flattenTiles`s Level-0/1/2-Schema auf: `themen`-Wrapper=Level 0, Top-Level-Thema=Level 1, Unterthema=Level 2). Ein Thema mit Kindern hat weiterhin ein `onPress` (selektiert es via `descendantTagIds` inkl. aller Unterthemen), bekommt also sowohl Aufklapp- als auch Trailing-Sprungaktion. „Eigener Filter" (`filterSheet.setOwnFilters`) ist eine einzelne Blatt-Kachel auf derselben Ebene wie „Lernreisen"/„Themen", öffnet unverändert das bestehende `FilterSheet` (inkl. seiner eigenen Themen-Sektion — bewusst doppelt vorhanden). Beide Listen sind alphabetisch nach der aktiven App-Sprache sortiert (`sortByLabel()`-Helfer, `localeCompare(..., i18n.language)`, reaktiv bei Sprachwechsel). Geteilte Akkordeon-Mechanik (Expand-State-Set, Level-0/1/2-Einrückung) lebt in `DiscoveryTile.tsx`/`flattenTiles()` — `EpochOverviewScreen`s eigenes `EpochTile` bleibt separat (eigene Jahr-Range- + Dauer-Badge-Darstellung, nicht generalisierbar) und speist weiterhin nur die Zeitreise-Sektion. Das 🏷-Filter-Icon im Header von `EpochOverviewScreen` ist entfallen (Dopplung mit der „Eigener Filter"-Kachel); `src/theme/cardGrid.ts` wurde mit den drei Screens gelöscht (nirgends sonst genutzt); `i18n`s `explore.title` ("Erkunden"/"Explore") ist die einzige noch benötigte Explore-Übersetzung und dient jetzt als Sektionstitel statt als Screen-Header.
- **Kurzbeschreibungen für Lernreisen/Themen + „Eigener Filter" verlässt beim Schließen die Übersicht:** `LearningJourney.descriptionKey` (bereits vorhanden, aber ungenutzt) und ein neues `Theme.descriptionKey` (analoges Pflichtfeld, `theme.<id>.description` in DE+EN für alle 12 Themen) werden jetzt als `TileNode.description` durchgereicht; `DiscoveryTile` rendert diese als gedämpfte Zeile unter dem Titel, oberhalb der Meta-Badge (Epochen-Tiles/„Ganzer Zeitstrahl"/„Eigener Filter" setzen das Feld nicht → keine Änderung dort). Zusätzlich fehlte beim Öffnen von „Eigener Filter" von der Landing Page aus ein sichtbarer „Anwenden"-Effekt: Kategorie-/Kultur-Änderungen wirken zwar sofort auf den State, aber `handleCloseFilterSheet` (`TimelineScreen.tsx`) verließ die Übersicht nicht — nur eine Themenauswahl tat das schon vorher, als Nebeneffekt von `applyThemeSelection`. `handleCloseFilterSheet` ruft jetzt zusätzlich `setShowOverview(false)`, sodass „Fertig"/✕ immer direkt zum (ggf. gefilterten) Zeitstrahl führt; aus dem Timeline-Header (🏷-Icon) geöffnet ändert sich nichts, da dort `showOverview` ohnehin schon `false` ist.
- **„Erkunden"-Kacheln optisch an „Zeitreise" angeglichen + „Ganzer Zeitstrahl" als Kachel (Folge des Vorstehenden):** `DiscoveryTile` färbt den Akzentbalken jetzt immer (`node.color ?? colors.accent`, statt nur bei explizit gesetztem `node.color`) und rendert `meta` als geränderte Badge-Pille statt als reinen Text — exakt im Stil von `EpochTile`s Dauer-Badge, damit „Erkunden" optisch als Fortsetzung derselben Kachelliste wie „Zeitreise" wirkt, nicht als eigenständiger, blasserer Stil. „Ganzen Zeitstrahl" ist kein eigenständiger Button mehr unterhalb der Epochen-Kacheln, sondern ein `TileNode` (`fullTimelineNode`) innerhalb von `erkundenNodes`, platziert direkt vor `ownFilterNode` — beide bilden gemeinsam die letzten zwei Einträge unter „Erkunden".
- **Detailgrad-Filter (`importance` verdrahtet):** Der Detailgrad (**Kinder / Schulwissen** / Standard / Alles) setzt `maxImportanceRank` als kumulativen Schwellwert in `filterVisible`/`queryVisible`. Default „Alles" (= alles sichtbar, abwärtskompatibel); Events ohne `importance` zählen als `extended`. Ergänzt den automatischen Zoom-LOD um eine manuelle Achse; persistiert als `detailLevel`. UI ist eine Segmented-Control direkt in `SettingsModal` (kein eigenständiges Component mehr — die frühere `DetailLevelSelector`-Komponente war verwaist, duplizierte dieselbe UI und wurde entfernt). Die unterste Stufe `core` = **Kinder/Schulwissen** (i18n `detailLevel.core`, EN „Kids / school basics") ist systematisch über **alle** Kategorien mit typischem Schulwissen bespielt (Stand: erdzeitalter 14, herrscher 54, nation 35, zivilisation 88, natur 46, kultur 13 core) — beim Ergänzen neuer Events dieselbe Balance halten und offensichtliches Schulwissen `importance: 'core'` geben. Die oberste Stufe `detail` (Spezialisten-Tiefe) deckt inzwischen alle sechs Kategorien ab (vorher fast ausschließlich `zivilisation`/`nation`) — `npm run coverage` zeigt die aktuelle Verteilung.
- **Geteilte Renderer-Bausteine (gegen Web/Native-Drift):** Alles, was in beiden Renderern identisch ist, liegt in eigenen Komponenten statt doppelt in den ~400-Zeilen-Dateien: `TimelineChrome` (Achsenzeile inkl. FPS-Overlay + Minimap + EpochBand + Breadcrumb) und `TimelineLaneLabels` (Label-Spalte). In `TimelineCanvasWeb`/`TimelineCanvasNative` bleibt nur, was echt divergiert: Skia-`Canvas` vs. RN-Views, der native Multi-Hit-Popover, der Web-Scroll-Wrapper und der Mausrad-Shim. **Neue gemeinsame Chrome-Elemente gehören in diese Komponenten, nicht in beide Renderer.** Web-only-Styles brauchen dort keinen Platform-Fork, solange das `Platform.select` keinen `default`-Zweig hat (dann ist es auf Native `undefined`) — so sind `position: sticky` auf Achsenzeile und Label-Spalte gelöst.
- **Zoom-Buttons fix außerhalb der ScrollView (`TimelineZoomCluster`, ⌖/+/−):** Wird **nicht** mehr von `TimelineCanvasWeb`/`TimelineCanvasNative` gerendert (dort scrollte er bei vielen aktiven Lanes mit dem Zeitstrahl-Inhalt aus dem sichtbaren Bereich heraus), sondern von `TimelineScreen` als Overlay-Sibling **über** der `canvasWrap`-`ScrollView`. `TimelineView` ist dafür mit `forwardRef` + `useImperativeHandle` gebaut und exportiert den Typ `TimelineViewHandle` (`{ zoomIn, zoomOut, jumpToToday }`); `TimelineScreen` hält einen `timelineViewRef` und ruft die Kommandos darüber imperativ auf. Neue Chrome-Elemente, die zwingend viewport-fix (nicht scroll-mitlaufend) sein müssen, gehören nach demselben Muster außerhalb der ScrollView in `TimelineScreen`, nicht in die Canvas-Renderer.
- **Navigation & Orientierung (konsolidiert, #213-Folge):** Der Zeitstrahl hatte mit `EpochBreadcrumbBar` (eigene Zeile unter dem Epochenband: Zoom-Pille + antippbarer Epochenpfad + Zeitraum) ein eigenständiges „Wo bin ich?"-Element, das die früheren `EpochChipBar`, `EpochNavArrows`, `TimelineBreadcrumb` und `ZoomLevelIndicator` ersetzte. #213 entfernte diese Zeile wieder komplett: die Zoom-Pille leakte interne LOD-Namen („Level 3"), die niemand direkt nutzt, und der Zeitraum duplizierte `TimeAxis`s eigene Tick-Labels. Das einzige eigenständige Signal, das sie trug — der Epochenpfad oberhalb dessen, was `EpochBand` selbst zeigt — lebt jetzt als kleiner Präfix-Chip in `EpochBand` selbst (siehe `TimelineChrome.tsx`-Kommentar). Verbleibende Sprung-Mechanismen: `TimelineMinimap` (Übersichtsleiste, s. u.), `EpochBand` (räumlicher Kontext, scrollt mit) und der Zoom-Cluster. Der Titelblock im Header ist das einzige Home-Control (der zusätzliche ⌂-Button ist entfallen).
- **Übersichtsleiste (`TimelineMinimap` + `contextRange.ts`, Overview + Detail):** Zeigt **nicht** den Gesamtzeitstrahl (linear wäre jeder historische Ausschnitt ein Stummel) und auch nicht die Eltern-Epoche (die Steinzeit macht 99,6 % der Menschheitsgeschichte aus), sondern `contextRangeForViewport()`: ~`CONTEXT_ZOOM_RATIO` (8)× den Viewport, per `niceCeil` auf 1/2/5×10ⁿ gerundet und auf ein Viertel-Raster gesnappt (Fenster bleibt beim Pannen stehen, die Box wandert), geklemmt auf `TIMELINE_START_YEAR..PRESENT_YEAR + PRESENT_RIGHT_BUFFER_YEARS`. Interaktion über das RN-Responder-System (Tap = animierter Sprung, Drag = Live-Scrub mit `handleMinimapJump(offset, false)`); das Fenster ist während eines Drags eingefroren. Links die zwei tiefsten Ebenen von `epochPathForViewport` des **Viewports** als Brotkrumen (`onZoomTo` → `zoomToFit`); Krumen, die `EpochBand` schon als Segment zeigt (`bandEpochsInView`), entfallen (#289) — ersetzt den früheren Pfad-Chip in `EpochBand`.
- **Settings-Menü (`SettingsModal`):** Bottom-Sheet-Modal, öffnet per ⚙-Icon im Header beider Screens. Drei Sections: Erscheinungsbild (Dark/Light-Mode-Toggle), Darstellung (Detailgrad, FPS-Monitor-Toggle), Sprache (DE/EN). Dark Mode via `ThemeContext`; Sprache via i18next + AsyncStorage-Persistenz.
- **Detailgrad-Hinweis beim ersten Start (`DetailLevelPrompt`):** Zentraler, einmaliger Dialog auf der Landing Page (nicht im Zeitstrahl), der auf den Detailgrad-Regler in den Einstellungen verweist statt ihn zu duplizieren. Persistiert als `detailLevelPromptSeen` (AsyncStorage via `usePersistedState`); „Zu den Einstellungen" setzt das Flag und öffnet direkt `SettingsModal`, „Später" setzt nur das Flag. Wird als Sibling neben `EpochOverviewScreen` gerendert, sichtbar solange `!detailPromptSeen`.
- **FPS-Monitor (#5):** `useFpsMonitor(enabled)` misst die Bildrate via Reanimated `useFrameCallback` (UI-Thread, 500ms-Sample-Fenster, `runOnJS` zurück zu React State); läuft nur bei `enabled=true` (kein Overhead im Default-Fall). `FpsMonitor`-Komponente rendert eine farbcodierte Pill (≥50 FPS grün, ≥30 gelb, sonst rot), non-interactive. In beiden Renderern (`TimelineCanvasWeb`/`TimelineCanvasNative`) im `topRightGroup`-Flex-Container (`timelineRenderShared.ts`); Kinder dieses Containers dürfen **nicht** selbst `position: absolute` sein, sonst überlappen sie sich am selben Eck. Seit der Navigations-Konsolidierung ist der FPS-Monitor das einzige Kind. Toggle „FPS-Monitor anzeigen" im Settings-Menü, persistiert als `showFpsMonitor` (Default: aus).
- **Kategorie „Kultur & Kunst" (`kultur`, Issue #76):** Sechste Kategorie in `src/theme/categories.ts` (Farbe `#A85FC2`, `laneOrder: 5` = unterste Lane) für gesellschaftliche Strömungen und Kunstgeschichte. Startete rein europäisch (Barock, Wiener Klassik, Weimarer Klassik, Romantik, Biedermeier, Impressionismus, Expressionismus, Bauhaus in `europa.json`) und deckt inzwischen 5 Kontinente ab: Asien (Ukiyo-e, Persische Miniaturmalerei, Mogulmalerei), Amerika (Mexikanischer Muralismus, Harlem Renaissance, Lateinamerikanischer Boom), Afrika (Négritude, Afrobeat), Ozeanien (Papunya-Tula-Punktmalerei, Hawaiianische Kulturrenaissance) — nur `global` bleibt bewusst leer, da die Kategorie inhärent an Kontinente/Kulturkreise gebunden ist. Nicht `defaultActive` (wie `nation`/`herrscher`). **`zivilisation` vs. `nation`:** konzeptionelle Abgrenzung für neue Inhalte in `docs/event-flags.md` dokumentiert (`zivilisation` = Völker/Wanderungen, `nation` = Staatsgebilde) — bestehende Events werden nicht rückwirkend migriert.
- **Kometen-/Asteroideneinschläge unter `erdzeitalter` (Issue #76):** `geo-vredefort-impakt`, `geo-sudbury-impakt`, `geo-tunguska-ereignis` in `erdzeitalter.json` markieren wichtige Einschlagsereignisse direkt in der Erdzeitalter-Lane (ergänzt den bereits vorhandenen Chicxulub-Eintrag unter `natur`).
- **Kinderdarstellung / Lernsprüche (`mnemonic`, Issue #171):** Optionales Schema-Feld `mnemonic?: string` für bekannte Eselsbrücken zu einzelnen Jahreszahlen (z. B. „753, Rom kroch aus dem Ei." bei `eu-herr-romulus`, „333 v. Chr. – bei Issos besiegt Alexander der Große die Perser." beim neuen Event `eu-schlacht-issos`). Wird im `EventDetailModal` unterhalb der Beschreibung hervorgehoben angezeigt (i18n-Label `event.mnemonic`), sofern gesetzt.
- **Kinderdarstellung / bekannte Geschichten (`story`, Issue #171-Folge):** Zweites optionales Schema-Feld `story?: string` neben `mnemonic` — anders als der kurze Jahres-Merkspruch ist `story` eine kurz nacherzählte Anekdote ohne Jahresbezug. Wird im `EventDetailModal` in einer eigenen Box unterhalb von `mnemonic` angezeigt (i18n-Label `event.story`), unabhängig davon ob `mnemonic` gesetzt ist. Bewusst über mehrere Kategorien/Kontinente gestreut statt nur Europa/Antike: `natur` (Archimedes „Störe meine Kreise nicht!", Newtons Apfel, Galileis „Und sie bewegt sich doch", Franklins Drachenexperiment, Marie Curies strahlende Notizbücher — alle `continent: 'global'`), `herrscher` (Buddhas Erwachen und Dschingis Khans Pfeilbündel in Asien, Kleopatras Tod in Afrika, Alexanders Gordischer Knoten und Diogenes' „Geh mir aus der Sonne" in Europa), `zivilisation` (Caesars „Auch du, Brutus?" bei seiner Ermordung). Datumsgenauigkeit vor thematischer Bequemlichkeit: Wo die Anekdote zeitlich nicht zum bestehenden Event passt (z. B. Caesars Ermordung 44 v. Chr. vs. Rubikon-Überschreitung 49 v. Chr.; Galileis Widerruf 1633 vs. Teleskop-Entdeckungen 1609), wird ein eigenes Event angelegt statt die Story ans falsche Datum zu hängen.
- **Lernreisen / geführter Kindermodus (`learningJourneys.ts`, Issue #171-Folge):** Kuratierte, lineare Touren durch vorhandene Events (inzwischen 29 Reisen: Überblick, Anekdoten, Erfindungen + thematische Touren je Region/Epoche/Thema). Eine `LearningJourney` ist bewusst **nur** `{ id, labelKey, descriptionKey, icon, eventIds }` — die Stationstexte kommen aus dem Event selbst (`title`/`description`/`story`/`mnemonic`), damit eine Reise keine Inhalte dupliziert und nicht auseinanderlaufen kann; der Wert liegt allein in der Kuratierung (welche ~15 der 600+ Events und in welcher Reihenfolge). `learningJourneys.test.ts` erzwingt, dass jede `eventId` existiert, keine Station doppelt vorkommt, die Reihenfolge chronologisch ist und die „Berühmte Geschichten"-Reise nur Stationen mit `story` enthält; `i18n.test.ts` erzwingt Labels in DE+EN (gleiches Muster wie der Epochen-Guard). UI: `LearningJourneyBar` (Overlay **außerhalb** der Canvas-ScrollView in `TimelineScreen`, wie `TimelineZoomCluster`) zeigt die Station statt eines Modals — ein Vollbild-Modal pro Schritt würde den Zeitstrahl verdecken, und das Sehen _wo in der Zeit_ die Station liegt ist der didaktische Punkt. Der Zoom-Cluster ist währenddessen ausgeblendet. Fortschritt: `activeJourneyId` ist Session-State (Modus), der Stationsindex wird pro Reise unter `learningJourneyProgress` persistiert (Fortsetzen von der Startseite; Abschluss der letzten Station löscht den Eintrag). Stationswechsel rufen `focusEvent` **direkt im Handler** auf — nicht per Effect auf die aktuelle Station, das flaggt `react-hooks/set-state-in-effect` als Kaskaden-Render.
- **`focusEvent(event, openDetail)` in `TimelineScreen`:** geteilter Helfer für Such-Sprünge und Lernreise-Stationen — aktiviert Kontinent des Ziels (sonst ist es unter den aktuellen Filtern unsichtbar), verlässt die Übersicht und setzt `jumpToEvent`. `TimelineView`s `jumpToEvent` hat dafür ein optionales `openDetail` (Default `true`); die Lernreise übergibt `false`, weil sie den Stationstext in ihrer eigenen Leiste rendert. Die Ziel-Kategorie wird über `focusCategory` (Session-State, nicht `persistedCategories`) sichtbar gemacht — analog zu `themeCategories`, um nicht dieselbe Art von Bug wiederzubeleben, die der Themen-Filter vorher hatte (dauerhaftes Mutieren der gespeicherten Kategorie-Auswahl). Während einer Lernreise ist die Stations-Kategorie dadurch die einzige sichtbare (`isJourneyActive` in `activeCategories`); außerhalb einer Reise wird sie additiv zur bestehenden Auswahl gezeigt. `focusCategory` wird beim Verlassen der Lernreise (`handleJourneyExit`) und beim Zurückkehren zur Übersicht (`handleHomePress`) sowie bei jeder manuellen Kategorie-Änderung (`toggleCategory`) zurückgesetzt.
- **Vertikaler Lane-Scroll bei Sprüngen (`scrollToEventLane`, #171-Lernreise-Folge):** `zoomToFit` löst nur den horizontalen Zeit-Zoom aus — lag das Ziel-Event in einer weit unten liegenden Lane (z. B. `herrscher`, oft erst durch den Sprung selbst aktiviert), blieb die Bar unsichtbar, weil nie vertikal gescrollt wurde. `TimelineView.scrollToEventLane` holt das nach, ausgelöst in der `jumpToEvent`-Handhabung (Suche **und** Lernreise). Zwei Besonderheiten, beide der Mühe wert, in Code-Kommentaren nachzulesen statt zu wiederholen:
  - **Timing:** `lanes`/`laneTops` kommen aus `computeLaneData` und beschreiben den _sichtbaren Viewport_ — direkt nach dem Sprung-Request also noch den _alten_ Viewport. Der Scroll läuft daher über `scrollToEventLaneRef` (stabiler Ref-Pattern wie `zoomToFitRef`) verzögert um dieselbe `ZOOM_MODAL_DELAY_MS`, mit der auch das Detail-Modal öffnet — erst dann spiegeln die Werte den neuen (gezoomten) Viewport.
  - **Web-Scroll-Ziel:** `TimelineChrome`/`TimelineLaneLabels` sind auf Web `position: sticky` — die eigentliche Scroll-Instanz ist die äußere `ScrollView` (`TimelineScreen`s `canvasScrollRef`), **nicht** der innere `overflowY:'auto'`-Wrapper in `TimelineCanvasWeb` (der ist in der Praxis inert, da er in einem höhen-unbegrenzten `ScrollView`-Content sitzt und sein `flex:1` nichts zum Flexen hat). `ScrollView.scrollTo()` selbst darf dabei **nicht** benutzt werden: react-native-web implementiert es über `node.scroll({top,left,behavior})` — die Options-Objekt-Form von `Element.scroll`/`scrollTo`, die auf diesem Element in echtem (nicht nur Test-)Chromium ein stiller No-op ist. Stattdessen wird über `getScrollableNode()` der rohe DOM-Node geholt und `.scrollTop` direkt gesetzt (verliert die Scroll-Animation, funktioniert aber zuverlässig). Nativ ist beides unproblematisch: `TimelineChrome` ist dort normaler Layout-Fluss (nicht sticky), daher braucht `scrollToEventLane` dort zusätzlich `measureLayout` gegen die äußere `ScrollView`, und `ScrollView.scrollTo()` funktioniert nativ wie erwartet.
  - Beide Canvas-Renderer sind dafür `forwardRef<View, Props>` auf den Lanes-Container (nicht auf den inerten Web-Wrapper); `TimelineView` hält dafür einen einzigen `lanesContainerRef`, der je nach Plattform an `TimelineCanvasWeb`/`TimelineCanvasNative` durchgereicht wird.
- **ThemeContext (`useTheme()`):** `ThemeProvider` in `App.tsx` liefert `{ isDark, colors, toggleTheme }`. `darkColors`/`lightColors` in `src/theme/ThemeContext.tsx`. Alle UI-Chrome-Komponenten nutzen `useTheme()` mit `makeStyles(colors)`-Pattern (dynamisch, per `useMemo`). **Canvas-Renderer** (Skia/Canvas2D) und deren Overlays bleiben dunkel (statische `colors`-Importe).

### Datenhaltung

- `src/data/` – statische Daten: 8 JSON-Dateien, 781 Events gesamt (europa, asien, afrika, amerika, ozeanien, erdzeitalter, natur-wissenschaft, detail-level)
- `src/data/schema.ts` – gemeinsames Event-Schema (`TimelineEvent` mit optionalen Feldern: `importance`, `tags`, `lineageId`, `regions` seit Phase 1.2; `tier` seit #70). `importance`/`lineageId`/`tier` sind verdrahtet: `importanceRank`/`passesImportance`-Helfer + `IMPORTANCE_RANK` speisen den Detailgrad-Filter; `lineageId` steuert Track-Zuordnung + Verbindungslinien; `tier` (`tierRank`/`TIER_RANK`) ist die primäre Zeilen-Sortier-Achse in `assignTracks`; `tags` speist sowohl `searchEvents()` als auch (seit #226) den Themen-Filter über `themes.ts`. `regions` bleibt Slot.
- `src/data/regions.ts` – `RegionConfig`-Typ + `REGIONS`-Skelett für hierarchische Geo-Filter (Phase 1.4; kein UI bis Phase 3)
- `src/data/themes.ts` – kuratierte, kontrollierte Themen-Vokabular für den Themen-Filter (#226): `Theme = {id, labelKey, tagIds, icon}` + `THEMES` + `themeById()`/`eventMatchesTheme()`. Siehe Besonderheiten oben.
- `docs/event-flags.md` – menschenlesbare Flag-Referenz: alle Event-Achsen mit Pflicht/optional, Werten, LOD-Tabelle (Phase 1.5)
- AsyncStorage-Keys: `activeCategories`, `selectedContinent`, `detailLevel`, `theme_isDark`, `i18n_language`, `showFpsMonitor`, `detailLevelPromptSeen` (alle via `usePersistedState` oder direkt AsyncStorage)

### Build & Test

```bash
npm test          # Jest-Tests
npm run lint      # ESLint (flat-config via eslint.config.cjs)
npm run type-check # TypeScript
npm run coverage   # Content-Coverage-Report (Kategorie × Kontinent / Detailgrad, s.u.)
npm run build:web  # Expo Web-Export (GitHub Pages)
```

**Content-Coverage-Report (`npm run coverage`, `scripts/coverage.js`):** Dev-only Node-Script (kein TS-Build nötig, liest die Event-JSONs direkt), zeigt zwei Konsolen-Tabellen — Events pro Kategorie × Kontinent und pro Kategorie × Detailgrad (`importance`) —, leere Kombinationen markiert mit „·". Reines Autoring-Werkzeug ohne App-UI; die Frage „wo haben wir noch inhaltliche Lücken?" ist ein Content-Pflege-Anliegen, kein Nutzer-Feature. Kategorie-/Kontinent-Reihenfolge orientiert sich an `src/theme/categories.ts`/`src/data/schema.ts`, unbekannte Werte werden automatisch angehängt statt verworfen.

### Environments

- **Web (Produktion):** https://s540d.github.io/Epic_Calendar/
- **Lokal:** `npx expo start --web`

---

## Module Structure

```
App.tsx
src/
├── components/
│   ├── TimelineView.tsx           # Komposition: Logik + Routing Web/Native
│   ├── TimelineCanvasWeb.tsx      # Web-Renderer (viewport-relativ, GestureDetector + Mausrad-Shim)
│   ├── TimelineCanvasNative.tsx   # Native-Renderer (Skia + Reanimated)
│   ├── TimelineChrome.tsx         # Geteilter Header-Stack: Achsenzeile + Minimap + EpochBand (kein Breadcrumb mehr, siehe #213-Folge oben)
│   ├── TimelineLaneLabels.tsx     # Geteilte Lane-Label-Spalte (rotierte Labels + Cluster-Badge)
│   ├── TimelineZoomCluster.tsx    # Zoom-Buttons (⌖ / + / −), gerendert von TimelineScreen außerhalb der ScrollView
│   ├── timelineRenderShared.ts    # Geteilte Konstanten/Helfer (beide Renderer)
│   ├── useTimelineViewport.ts     # Viewport-State + Zoom/Pan/Jump-Commands (unified web+native)
│   ├── useTimelineGestures.ts     # RNGH Pan/Pinch/Tap-Gesten
│   ├── TimeAxis.tsx               # Zeitachse
│   ├── FpsMonitor.tsx             # FPS-Overlay-Pill (#5, opt-in via Settings, Layout via topRightGroup)
│   ├── useFpsMonitor.ts           # Reanimated useFrameCallback-Hook für FpsMonitor
│   ├── TimelineMinimap.tsx        # Übersichtsleiste: adaptives Kontextfenster + Viewport-Box + Pfad-Brotkrumen (Tap/Drag + a11y)
│   ├── EpochBand.tsx              # Visuelles Epochen-Band, zoomabhängig verfeinert (Ebene via epochBandDepth)
│   ├── EpochOverviewScreen.tsx    # Landing Page: drei Sektionen (Zeitreise/Lernreisen/Themen), je eine aufklappbare DiscoveryTile-Liste + "Eigener Filter"-Kachel
│   ├── DiscoveryTile.tsx          # Geteilte Akkordeon-Kachel + flattenTiles() für Lernreisen/Themen (generalisiert aus EpochOverviewScreens EpochTile)
│   ├── FilterChipBar.tsx          # Kategorie-/Kontinent-Filter
│   ├── SettingsModal.tsx          # Settings-Bottom-Sheet (Dark Mode, Detailgrad, FPS-Monitor, Sprache)
│   ├── DetailLevelPrompt.tsx      # Einmaliger Detailgrad-Hinweis auf der Landing Page, verweist auf SettingsModal
│   ├── SearchModal.tsx            # Such-Bottom-Sheet (#146 A): Ereignis-/Jahr-Suche, Tap → jumpToEvent/jumpToYear
│   ├── LandmarkTimeline.tsx       # Landmark-Zeitstrahl auf der Landing Page (linear; Urknall außerhalb der Skala)
│   ├── ContinentTabBar.tsx        # Kontinent-Auswahl
│   └── ui/                        # Shared UI-Primitives
├── data/
│   ├── schema.ts              # Event-Typen (inkl. optionale Slots: importance, tags, lineageId, regions)
│   ├── regions.ts             # RegionConfig + REGIONS-Skelett (Phase 1.4, kein UI)
│   ├── themes.ts              # Kuratiertes Themen-Vokabular + eventMatchesTheme() für den Themen-Filter (#226)
│   ├── events/                # Statische JSON-Daten: europa (215), asien (101), afrika (85), amerika (88), ozeanien (55), erdzeitalter (47), natur-wissenschaft (97), detail-level (93) → 781 Events gesamt
│   └── ...
├── timeline/
│   ├── culling.ts             # Viewport-Culling + computeLaneData() (opt. eventIndex, maxImportanceRank) + lineage-aware assignTracks + computeLineageConnectors
│   ├── eventIndex.ts          # EventIndex: Kategorie-partitioniert, Binärsuche O(hits+log n)
│   ├── lod.ts                 # Level of Detail + T_MIN/T_MAX/FULL_T_SPAN
│   ├── scale.ts               # yearToT, tToYear, pixelToYear
│   ├── epoch.ts               # Einzige Epochen-Quelle: NAVIGATION_EPOCHS-Baum + Pfad-/Tiefen-Helfer
│   ├── formatYear.ts          # Jahr-Formatierung
│   ├── search.ts              # searchEvents (title/culture/tags) + parseYearQuery (#146 A)
│   ├── contextRange.ts        # Kontextfenster der Übersichtsleiste (contextRangeForViewport, niceCeil)
│   └── __tests__/
│       └── testUtils.ts       # makeEvent() + baseVisibilityFilter — geteilte Fixtures für Timeline-Logik-Tests
├── theme/
│   ├── tokens.ts              # Design-Tokens (statisch; canvas-Komponenten nutzen dies direkt)
│   └── ThemeContext.tsx       # ThemeProvider + useTheme() + darkColors/lightColors
└── screens/
    ├── TimelineScreen.tsx     # Haupt-Screen: Landing Page ↔ Timeline-Umschaltung + SettingsModal/DetailLevelPrompt + fixer Zoom-Cluster
    └── EventDetailModal.tsx
```

---

## Architektur-Patterns (TimelineView)

### tapDataRef-Pattern

Stabile `useCallback([], [])` Tap-Handler, die aktuellen Viewport-State über einen Ref lesen:

```ts
const tapDataRef = useRef({ lanes, laneTops, visibleByLane, tracksByLane, jsOffsetX, jsPixelsPerUnit });
useLayoutEffect(() => { Object.assign(tapDataRef.current, { ... }); }); // no deps → every render
const handleCanvasTap = useCallback((px, py) => {
  const { ... } = tapDataRef.current; // immer aktuell
}, []);
```

### zoomToFitRef-Pattern

`zoomToFit` ist ein `useCallback` mit `[canvasWidth, ...]` als Deps. Stable-Handler wie `handleCanvasTap` rufen ihn über einen Ref auf:

```ts
const zoomToFitRef = useRef<...>(() => {});
useLayoutEffect(() => { zoomToFitRef.current = zoomToFit; }, [zoomToFit]);
```

### Gesture-Memoisation

Alle RNGH-Gesten via `useMemo`, Reanimated Shared Values sind stabile Refs:

```ts
const panGesture = useMemo(() => Gesture.Pan()..., [canvasWidth, startOffsetX, offsetX, pixelsPerUnit]);
const gesture = useMemo(() => Gesture.Simultaneous(pan, pinch, exclusive), [pan, pinch, exclusive]);
```

### makeStyles-Pattern (Theming)

UI-Chrome-Komponenten definieren Styles als Funktion über `ThemeColors` und rufen sie per `useMemo` auf:

```ts
const { colors } = useTheme();
const styles = useMemo(() => makeStyles(colors), [colors]);

function makeStyles(colors: ThemeColors) {
  return StyleSheet.create({
    root: { backgroundColor: colors.bg },
    // ...
  });
}
```

Canvas-Overlay-Komponenten (EpochBand, TimelineMinimap, …) nutzen weiterhin statische `colors`-Imports aus `tokens.ts` — der Canvas-Hintergrund bleibt immer dunkel.

---

## Bekannte Eigenheiten

- `baseUrl: '/Epic_Calendar'` in `app.json` – für GitHub Pages nötig
- **GitHub „Automatically delete head branches"** löscht `testing` nach einem testing→main-PR-Merge, auch bei echtem Merge-Commit (kein Squash) – das Repo-Setting greift branch-agnostisch. Nach jedem testing→main-Merge prüfen, ob `origin/testing` noch existiert; falls nicht, sofort wiederherstellen: `git push origin origin/main:refs/heads/testing` (siehe Policy oben: fehlender `testing`/`main`-Branch ist ein Defekt, kein Aufräum-Signal). Langfristige Lösung wäre das Repo-Setting für `testing`/`main` zu deaktivieren.
- **`package-lock.json` kann trotz grüner CI außer Sync geraten** – `ci.yml` installiert tolerant (`npm install`), `deploy.yml` dagegen strikt (`npm ci`) und deckt eine driftende Lockfile daher erst nach dem Merge auf. **Vor jedem Dependency-Update/SDK-Bump lokal `rm -rf node_modules && npm ci` gegenprüfen** (nicht nur `npm install`). Vorfalls-Details (Datum, betroffene PRs/Runs, Diagnose): lokale `docs/private/INCIDENTS.md` (gitignored, siehe `[GLOBAL POLICY]` → „CLAUDE.MD-WARTUNG" in project-templates, Issue #160).
- **Web-HTML-Template (#149):** Bei Metro-Web (kein Expo Router) wird das HTML-Template aus `public/index.html` gelesen (nicht `web/index.html` – das ist der alte `@expo/webpack-config`-Pfad und wird von Metro ignoriert). `public/` wird von `expo export --platform web` 1:1 nach `dist/` kopiert – auch `robots.txt`/`sitemap.xml` liegen dort.
- Skia auf Web: kein `WithSkiaWeb` – weiße Seite → Standard-ScrollView-Fallback
- **Versions-Pins (Stand Upgrade #221):** Expo SDK 57 liefert React 19 / RN 0.86 / Reanimated 4 als Companion-Versionen; `newArchEnabled: true` in `app.json`. Bewusst **nicht** angehoben: `react-native-gesture-handler` bleibt 2.x (3.x ohne Nutzen, siehe Folge-Issue), `eslint` bleibt 9.x (`eslint-plugin-import` ohne ESLint-10-Support), `jest` bleibt 29.x. Dependabot ignoriert Majors dieser Pakete (`.github/dependabot.yml`). Companion-Versionen immer via `npx expo install --check` statt manuell wählen.
- **Komponenten-Tests für `useTheme()`-Komponenten brauchen den AsyncStorage-Mock:** `jest.config.js`s `testEnvironment: 'node'` hat kein natives AsyncStorage-Modul; jede Komponente, die über `ThemeContext` (`useTheme()`) läuft, importiert es transitiv und crasht beim Require sonst mit `NativeModule: AsyncStorage is null`. `jest.setup.js` (via `setupFiles`) mockt es einmalig zentral (`jest.mock('@react-native-async-storage/async-storage', ...)`) – neue Tests brauchen dafür keinen eigenen Mock mehr.
- ESLint: **flat-config** in `eslint.config.cjs` (via `@eslint/eslintrc` FlatCompat)
- `react-hooks/refs` ist eine **valide** Expo-extended ESLint-Regel. Sie flaggt RNGH `.onEnd`-Callbacks in `useMemo` als false positive (Callbacks laufen außerhalb des Renders). Fix: `// eslint-disable-next-line react-hooks/refs` direkt vor `.onEnd(...)`.
- `react-hooks/immutability` wird für Reanimated `.value`-Writes auf `'warn'` heruntergesetzt (Worklets schreiben intentional auf Shared Values).
- Web-Pfad: `WEB_PPU` ist ein lokaler Alias für `jsPixelsPerUnit` — kein separater Wert.
- `TFunction` aus `i18next` als Typ für Helper-Funktionen, die `t` übergeben bekommen — `(k: string) => string` oder `(k: string, o?: object) => string` ist inkompatibel mit dem strikten `TFunction<"translation", undefined>`-Typ.
- `useTimelineViewport` akzeptiert `initialEpochRange?: { startYear: number; endYear: number }` — setzt den Anfangs-Viewport auf die gewählte Epoche (statt `humanHistoryViewState`). Wird beim Remount von `TimelineView` ausgewertet (kein Laufzeit-Update nach Mount).
- `EpochOverviewScreen` → `TimelineScreen`: Navigation via `showOverview`-State in `TimelineScreen.tsx`. `TimelineView` mountet neu bei jedem Epochen-Wechsel (kein `resetKey` mehr nötig).
- `EpochOverviewScreen` erhält **kein** `onToggleLanguage`/`currentLanguage` mehr — stattdessen `onOpenSettings`, das den `SettingsModal` in `TimelineScreen` öffnet.
- `SettingsModal` liegt immer als `<>…</>` Sibling beider Screens in `TimelineScreen`; Modal-Visible-State bleibt in `TimelineScreen`. Dadurch ist das Modal auch auf dem Overview-Screen erreichbar.
- `SearchModal` folgt demselben Sibling-Pattern wie `SettingsModal` (#146 A) — erreichbar von beiden Screens. Anders als `epochRange` (nur beim Mount ausgewertet) reagieren `TimelineView`s `jumpToEvent`/`jumpToYear`-Props auf **jede** Änderung via `requestId` (monoton hochgezählt in `TimelineScreen`, nicht `event.id`), damit ein erneuter Sprung zum selben Ziel die Animation erneut auslöst. Bei Event-Treffern setzt `handleSearchSelectEvent` in `TimelineScreen` zuerst Kategorie/Kontinent, damit das Ziel-Event unter den aktiven Filtern überhaupt sichtbar ist, bevor der Zoom-Jump feuert.

## Do's and Don'ts

### ✅ Do:

- i18n für alle User-Texte (DE + EN)
- CHANGELOG.md bei user-facing Änderungen aktualisieren
- LOD-Bänder bei neuen Events prüfen
- Tests für Timeline-Logik schreiben
- Komponenten-Tests via `@testing-library/react-native` in `src/components/__tests__/` (Jest matcht `*.test.tsx`; `import '@/i18n'` liefert echte Übersetzungen, da i18next synchron initialisiert)
- Hit-Test und Skia-Loop immer auf `MAX_EVENTS_PER_LANE` cappen
- `src/timeline/__tests__/testUtils.ts` für neue Timeline-Logik-Tests nutzen: `makeEvent(partial)` (Event-Factory, `title` defaultet auf `id`) + `baseVisibilityFilter` (Standard-`VisibilityFilter`, Jahr 0–1000/Zoom 4/Europa) — nicht erneut lokal duplizieren (vormals dreifach in `culling.test.ts`/`eventIndex.test.ts`/`search.test.ts`)

### ❌ Don't:

- Keine direkten main-Commits
- Keine hardcodierten deutschen/englischen Strings
- Kein `WithSkiaWeb` importieren (bricht Web-Build)
- Nicht `--no-verify` nutzen außer auf explizite Bitte
- `trackMap?.get(ev.id) ?? 0` im Hit-Test — stattdessen `=== undefined` prüfen und skippen

## Offene Issues (legitim)

_Keine offenen Issues aus der letzten Runde — #76 (Mehr Inhalte), #162 (Farblogik), #163 (Länder-/Kultur-Filter) und #171 (Lernsprüche) sind umgesetzt bzw. geschlossen. #226 (Themen-Tags): kuratiertes Themen-Vokabular, Filter im `FilterSheet` sowie eigene Startseiten-Sektion umgesetzt; mögliche Folgeschritte (Mehrfachauswahl, weitere Themen/gezielte Content-Pflege über die bisherigen Tags hinaus) bewusst nicht Teil dieses Schritts._

## Referenzen

- [GitHub Issues](https://github.com/S540d/Epic_Calendar/issues)
- [project-templates Standards](https://github.com/S540d/project-templates)

<!-- GLOBAL POLICY:START -->
## Backup-Modell (Testphase seit 2026-12-17) – hier später weitermachen

Synology Drive soll den Projektordner (inkl. `node_modules`) künftig **nicht** mehr
synchronisieren. Gesichert wird nur noch, was nicht in Git liegt (Keystore, credentials,
`aab-archive/`, `docs/private/`, Store-Assets): unter `private/` – ein gitignorter Symlink auf
`~/Documents/Programmierung/_private/<Repo>/`, den Drive sichert.

- **Stand:** Pilot nur in EnergyPriceGermany (PR #584). Dieses Repo ist **noch nicht** umgestellt.
  Signing-Keystores liegen bereits zentral in `_private/Keystore/`; `Projects/Keystore` ist ein
  Symlink darauf, bestehende Pfade funktionieren weiter.
- **Weiter erst nach** dem nächsten erfolgreichen Android-Build über die neuen Pfade. Dann:
  Regel in project-templates, Skript `link-private.sh`, dieses Repo umstellen (Pfade in
  CLAUDE.md/Skripten/Skills auf `private/…`), zuletzt `/Programmierung/Projects` in Drive abwählen.
- **Fallstrick:** Einen von Drive synchronisierten Ordner nie in einem Schritt durch einen
  gleichnamigen Symlink ersetzen – Drive legt dann eine `…_Conflict`-Kopie an und holt den leeren
  Ordner zurück. Erst verschieben, Drive-Sync abwarten, dann Symlink setzen.

## [GLOBAL POLICY]

> Automatisch synchronisiert aus project-templates (Issue #7). Nicht manuell editieren –
> Änderungen hier werden beim nächsten Sync überschrieben. Quelle anpassen statt lokal.

- PRs immer gegen `testing`, nie direkt gegen `staging` oder `main`
- Merge auf `main` nur mit expliziter schriftlicher Freigabe
- `--delete-branch` nur für Feature-Branches (nie staging/testing)
- **Lokales Branch-Cleanup:** `main` und `testing` NIE löschen — auch nicht beim Bulk-Delete verwaister `[gone]`-Branches. Ein fehlender `origin/main`/`origin/testing` ist ein **wiederherzustellender Defekt** (lokal behalten, nach origin zurückpushen), kein Aufräum-Signal.
- `--no-verify` nur auf explizite Bitte
- **Vor jedem Push: lokale Tests ausführen** (`npm test` bzw. projektspezifischer Test-Befehl) – kein Push ohne grüne lokale Tests
- **Kein Merge bei CI-Fail** – Branch Protection erzwingt das technisch; nie mit `--admin` umgehen außer auf explizite Bitte
- **Zugehöriges Issue beim Merge schließen** (Issue #111): `Closes #X` im PR-Body greift nur beim Merge in den Default-Branch (`main`) — bei PRs nach `testing` also **nie**. Das Issue nach dem Merge manuell schließen (`gh issue close <N> -c "Umgesetzt in #<PR>, gemergt nach \`testing\`."`), sonst bleiben erledigte Issues offen liegen. Ausnahme: Sammel-/Meta-Issues, die ein Teil-PR nur anteilig abarbeitet — die bleiben offen. `Closes #X` trotzdem im PR-Body lassen: es erzeugt die sichtbare Verknüpfung.
- **Vor dem Start an einem offenen Issue** (Issue #152): prüfen, ob ein Branch/PR `feature/issue-<N>-*` existiert und bereits in `testing` gemergt ist (`gh pr list --state all --search "issue-<N>"`). Offene Checkboxen ≠ offene Arbeit — sonst wird Erledigtes doppelt umgesetzt.

## [ANDROID BUILD – PFLICHTREGELN]

- **Neue Node-Major-Version (#195):** Vor dem ersten Release-AAB auf einer neuen Node-Major-Version (z. B. Wechsel von `.nvmrc` 22 → 26) zuerst ein **Test-AAB** bauen – lokal, ohne Upload, auf dem Gerät installieren und durchklicken. Erst danach das reguläre Release-AAB.
- **Git-Tag** nach jedem Play-Store-Upload setzen: `git tag vX.Y.Z && git push origin vX.Y.Z` – der Tag markiert den tatsächlich veröffentlichten Stand und dient als Changelog-Baseline für den nächsten Build
- **EAS Local Build (DrawFromMemory):** Workingdir vor jedem Build leeren: `rm -rf ~/tmp/eas-build && mkdir -p ~/tmp/eas-build` – ein nicht-leeres Verzeichnis bricht den Build sofort ab
- **Disk-Check vor jedem Android-Build: mind. 20 GB frei**, sonst abbrechen. Der Gradle-Cache wird nach jedem Build geleert (siehe nächster Punkt), der Build lädt ~7 GB Abhängigkeiten neu und braucht zusätzlich Platz für native Builds (Skia/CMake, EAS-Arbeitskopie ~6 GB). 16 GB Start-Puffer reichten am 2026-12-15 nur knapp. Freigegeben ohne Rückfrage: `npm cache clean --force && rm -rf ~/.npm/_npx`; alles andere (Docker, `node_modules`, SDK-Teile) nur nach Rückfrage
- **Build-Caches nach erfolgreichem Release-Build freigeben:** Releases kommen ca. 1×/Monat oder seltener – `~/.gradle/caches`, EAS-Arbeitskopie und generierte `android/`-/`build/`-Ordner nach Build + Archivierung löschen (`~/.gradle/wrapper`, Keystores, `aab-archive/` bleiben). Bei fehlgeschlagenem Build Caches behalten. Im Android-SDK nur die tatsächlich genutzte NDK-Version behalten (je ~2,4 GB). Ablauf: `build-android`-Skill, Schritt 11
- **JAVA_HOME** für EAS/Expo-Builds explizit auf Android Studio JBR setzen: `export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"`
- **Gradle-Lock nach Absturz:** Bei "Cannot lock file hash cache"-Fehler Daemons stoppen: `pkill -f GradleDaemon`, dann Workingdir leeren und neu starten
- **AAB-Archiv:** Gebaute Release-AABs in einem **gitignored** `aab-archive/`-Verzeichnis im Repo-Root ablegen (in `.gitignore` aufnehmen – AABs sind 3–110 MB und gehören nie in die Git-History). Benennung: `<Projekt>-vX.Y.Z-vc<versionCode>-YYYY-MM-DD.aab`. **Retention: max. 2 Dateien** (aktuelles Release + ein Vorgänger für schnelles Rollback); ältere AABs löschen. Der Git-Tag `vX.Y.Z` ist die eigentliche Release-Baseline – ältere AABs lassen sich daraus jederzeit neu bauen.

## [CLAUDE.MD-WARTUNG]

- **CLAUDE.md bleibt bei maximal 300 Zeilen** (Issue #160): Sie wird bei jeder Session vollständig in den Kontext geladen. Beschreibt ein Abschnitt einen konkreten Vorfall, gehören maximal 2-3 Zeilen (Kernregel + kurzer Auslöser-Kontext) + ein Link auf `docs/private/INCIDENTS.md` hinein; aktuell gültiges Architektur-/Prozesswissen, das kein Vorfall ist, aber zu ausführlich für CLAUDE.md, gehört in versionierte `docs/*.md`-Dateien (z. B. `docs/ARCHITECTURE.md`). Die Schwelle ist ein Prüf-Auslöser, kein Zwang, bewusst dort gehaltenes, aktuelles Architekturwissen aus CLAUDE.md zu verdrängen. Aktiv gekürzt wird erst ab 500 Zeilen; Dateien zwischen 300 und 500 Zeilen werden im Turnus nicht angefasst. Ausführlicher Prozess, Checkliste und Stand pro Projekt: https://github.com/S540d/project-templates/blob/main/dev-standards/claude-md-maintenance.md
- **`docs/private/INCIDENTS.md` ist bewusst gitignored** — reine lokale Gedächtnisstütze wie Memory, kein Teil des geteilten Repo-Zustands. In jedem Projekt mit dieser Datei muss `.gitignore` einen Eintrag `docs/private/` enthalten; existiert die Datei bereits versioniert (z. B. als `docs/INCIDENTS.md`), gehört sie nach `docs/private/` verschoben und per `git rm --cached` aus dem Tracking genommen.
- **Regelmäßig `/simplify` auf CLAUDE.md ausführen**, nicht nur einmalig beim Überschreiten der Schwelle — Ziel ist dauerhaft niedriger Token-Verbrauch pro Session statt zyklischem Anwachsen und Zurückkürzen in großen Sprüngen.

## [CODE HEALTH AUDIT]

- **Wiederkehrendes Code-Health-Audit** (Ballast/Architektur: God Components, Boilerplate-Duplikation, toter Code, Dependency-Bloat, Test-Integrität, Design-Konsistenz, Bundle-Größe) alle ~3 Monate oder ~15 gemergte Feature-PRs (je nachdem was zuerst eintritt). Checkliste + Ablauf: https://github.com/S540d/project-templates/blob/main/dev-standards/code-health-audit.md — Ergebnis ist immer ein Issue im jeweiligen Projekt-Repo, nie in project-templates.

## [SIMPLIFY-AUDIT]

- **Wiederkehrender `/simplify`-Durchlauf auf den Quellcode** (Reuse, Simplification, Efficiency, Altitude) alle ~3 Monate oder ~15 gemergte Feature-PRs (je nachdem was zuerst eintritt), gleiche Kadenz wie das Code-Health-Audit. Anders als dieses wendet er die Fixes direkt an: Ergebnis ist ein PR gegen den projektüblichen Ziel-Branch, nur kleine, verhaltensneutrale Refactorings (bei Unsicherheit Finding auslassen). Ablauf: https://github.com/S540d/project-templates/blob/main/dev-standards/simplify-audit.md

## [ÜBER-ABSCHNITT]

- **Einheitlicher „Über"-Abschnitt im Settingsmenü** (Issue #150): Jedes Web-Projekt zeigt „Über" als Eintrag in einem `⋮`-Settingsmenü (kein Footer — wird bei Bedarf neu angelegt, auch für aktuell menülose Projekte). Fester Vollausbau: App-Name, Version, Impressum, Datenschutz, Quellcode, Play Store, Feedback — nicht zutreffende Felder werden weggelassen, nie umsortiert. Spezifikation: https://github.com/S540d/project-templates/blob/main/dev-standards/about-section.md — Umsetzung ist immer ein Issue im jeweiligen Projekt-Repo, nie in project-templates.

## [CI – CACHE-CLEANUP]

- **Cache-Cleanup-Workflow** (`.github/workflows/cache-cleanup.yml`) in jedem Repo mit GitHub-Actions-Caches: löscht wöchentlich (So 03:00 UTC) bzw. on-demand alle Action-Caches älter als der jeweils letzte Lauf. GitHub-Limit ist 10 GB pro Repo – ohne Cleanup laufen Build-Caches (node_modules, Gradle, Expo) voll und verdrängen frische Einträge. Vorlage: `cache-cleanup.yml` in project-templates.

## [COMMUNITY-STANDARDS]

- **Einheitliche Community-Dateien** (Issue #196): `CODE_OF_CONDUCT.md` und `CONTRIBUTING.md` liegen **zentral** in `S540d/.github` und gelten für alle Repos ohne eigene Datei — keine projekteigenen Kopien anlegen. `SECURITY.md` (Vorlage `automation-templates/SECURITY.md`) und `LICENSE` liegen je Repo. Lizenz-Standard ist **PolyForm Noncommercial 1.0.0** (`package.json`: `PolyForm-Noncommercial-1.0.0`); Drittinhalte mit eigener Lizenz separat ausweisen.
- **Keine Issue-/PR-Templates** (`.github/ISSUE_TEMPLATE/`, `PULL_REQUEST_TEMPLATE*`): werden nicht genutzt und nicht angelegt. Checklisten gehören nach `docs/`, nicht nach `.github/ISSUE_TEMPLATE/`.
- **Repo-Description** (GitHub-Einstellung) ist gesetzt und enthält **nur funktionale Hinweise für Anwender** (eine Zeile, kein Tech-Stack, keine Setup-/Clone-Hinweise).
<!-- GLOBAL POLICY:END -->
