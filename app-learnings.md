# App-Learnings (übergreifend)

Startpunkt für neue App-Projekte. Stand: 01.12.2026 (ergänzt um Lehren aus Anwesenheit, Wettkampf, Material, Spielesammlung, Schlagwörter, Inhaltsausbau und Wörterbuch der Japanisch-App sowie der Weltreise-App).
Quellen: README, Backup- und Konzeptdateien, `package.json`, Ordnerstruktur und Commit-Historie von `japanischApp`, `Unterrichtsorganizer` und `Weltreise`.
Kennzeichnung: ohne Zusatz = in den Dateien belegt · **(abgeleitet)** = meine Schlussfolgerung daraus.

## 1. Übersicht der Apps
- **日本語 Lern-App**: https://github.com/PhilippWagner94/japanischApp
  - Japanisch-Lern-PWA als Duolingo-Ersatz: 43 Lektionen à 10 Übungen (588 Inhaltswörter), Wiederholungssystem (SRS), Kanji-Werkstatt, durchsuchbares Wörterbuch, Sprachausgabe und Spracherkennung über die Browser-APIs.
  - Stack: React 18, TypeScript, Vite, vite-plugin-pwa. Daten in `localStorage`.
  - Status: aktiv genutzt, Version 2.5 (README, PROJEKT-BACKUP.md). Seit 2.3 automatisches Cloud-Backup in `Apps_privat/japanisch/stand.json`.
- **Unterrichtsorganizer**: https://github.com/PhilippWagner94/Unterrichtsorganizer
  - Planungs-PWA für Grundschul-Sport in Sachsen: Jahresplan, Kalender, Klassen, Noten, Spiele, Wettkämpfe, Arbeitszeit, Foto-Import mit lokaler OCR.
  - Stack: React 18, TypeScript, Vite, PWA, Dexie (IndexedDB), jsPDF, tesseract.js.
  - Status: in aktiver Entwicklung (28 Commits seit 26.11.2026). Hauptgerät ist das iPhone (KONZEPT.md).
- **Weltreise**: https://github.com/PhilippWagner94/Weltreise
  - Gemeinsame Reise-PWA für zwei Personen (iPhone und Android): Globus mit Ländern, Regionen und Orten, Reiseverlauf mit Routen (Flugbögen, Seewege), Reisepläne aus Claude, Statistik, Wunschliste mit Match, Ausgaben, Tagebuch, Lieblingsorte.
  - Stack: React 18, TypeScript, Vite, PWA, MapLibre GL 5 (Globus), OpenFreeMap, Natural Earth. Daten in `localStorage`, Abgleich über ein privates GitHub-Repo.
  - Status: Version 0.7.0 (01.12.2026), alle Konzept-Phasen umgesetzt (PROJEKT-BACKUP.md).

## 2. Bevorzugter Tech-Stack
- **React 18 + TypeScript (strict) + Vite 5**, Tests mit **Vitest**. In beiden Apps identisch, gleiche Versionen in `app/package.json`.
- **PWA über `vite-plugin-pwa`** (`registerType: 'autoUpdate'`). Damit wird aus „Zum Home-Bildschirm“ eine eigene App, die auch offline läuft.
- **react-router-dom mit HashRouter**. **(abgeleitet)** Der HashRouter wurde gewählt, weil GitHub Pages ohne Server-Rewrites auskommen muss.
- **Hosting: GitHub Pages über GitHub Actions.** Der Workflow `deploy.yml` führt `npm ci`, `npm test` und `npm run build` aus und veröffentlicht dann.
- **Kein Server, kein Login, keine KI-Dienste; alle Daten bleiben lokal.** So in beiden READMEs. Grund: Datenschutz (Schülerdaten) und kostenlos.
  - Ausnahme Weltreise: Zwei Personen brauchen einen gemeinsamen Stand. Lösung ohne eigenen Server: öffentliches Code-Repo plus **privates Daten-Repo**, das die App über die GitHub-API liest und schreibt (siehe Abschnitt 9).
- **Privates Daten-Repo für alle Apps: [PhilippWagner94/Apps_privat](https://github.com/PhilippWagner94/Apps_privat).** **Ausnahme: Unterrichtsorganizer.** Dort sind Schülerdaten und Noten gespeichert. Sie dürfen das Gerät nie verlassen, also kein Abgleich, kein Backup und kein Speicherstand in irgendeinem Repo oder Cloud-Dienst. Sicherung nur als Datei-Export auf das eigene Gerät. Für die übrigen Apps gilt: können Backups, Speicherstände und der Abgleich zwischen Geräten oder Personen jeder App liegen. Einzige Regel: **jede App legt ihre JSON-Datei unter einem eindeutigen Namen ab**, am besten in einem eigenen Ordner (`weltreise/reisen.json`, später z. B. `japanisch/stand.json`). Zugriff über einen fine-grained Token, nur für dieses Repo, „Contents: Read and write“. Der Token gilt für das ganze Repo; Franzi darf ausdrücklich alles sehen. Repo-Name und Pfad stehen in der App an einer Stelle (Weltreise: `REPO` in `app/src/lib/githubSync.ts`).
- **Speicher:** Dexie/IndexedDB bei vielen verknüpften Daten und Bildern (Unterricht). `localStorage` mit einem JSON-Objekt bei kleinem Zustand (Japanisch).

## 3. Was gut funktioniert hat
- **Konzept vor Code**: `docs/KONZEPT.md` (Rahmenbedingungen, Datenmodell, Umsetzung in Phasen) und danach Commits „Phase 1 … 4“. **(abgeleitet)** Dadurch gab es wenig Umbau.
- **Feature-Ordner**: `src/features/<bereich>/`, dazu `lib/` für reine Fachlogik (testbar), `db/` und `components/`. Bei Japanisch analog: `core/`, `data/`, `quiz/`, `player/`, `views/`.
- **Fachlogik als reine Funktionen mit Tests**, z. B. `lib/*.test.ts` und `db/backup.test.ts` mit `fake-indexeddb`, `lesson/slots.test.ts`.
- **Backup als JSON-Export/-Import** in beiden Apps, inklusive Formatkennung und Version. Unterricht kodiert Bilder als base64 und fordert persistenten Speicher an.
- **Inhalte als typisierte Datendateien** (`data/*.ts`). Neue Inhalte bedeuten nur einen neuen Eintrag. Belegt durch die Commits „Inhaltsausbau c23–c34“, bei denen fast nur `data/` geändert wurde.
- **Backup- bzw. Projektdatei für Claude** (`PROJEKT-BACKUP.md`, `KONZEPT.md`, `HANDBUCH.md`): Sie hält Stand, Entscheidungen und Konventionen für neue Chats fest.
- **Mobile-Muster**: Navigation unten, große Tippflächen, Safe-Area. Sortieren mit ▲▼-Knöpfen statt Ziehen, weil Ziehen auf iOS unzuverlässig ist (README Unterricht).
- **Automatischer Browser-Testlauf (Playwright)**, der alle Lektionen durchspielt. Er war der Abnahmetest für den Umbau auf Version 2.0.
- **Einmalige Migrationen per Einstellungs-Flag** (Unterricht, `db/seed.ts`: `ergaenzung-basistests`, `ergaenzung-tags-v1`). Neue Standarddaten oder Aufräumaktionen erreichen so auch bestehende Installationen, ohne Gelöschtes oder Bearbeitetes erneut anzulegen. **(abgeleitet)** Jede Datenänderung an Standardinhalten gehört in eine solche Migration.
- **Import normalisiert Daten mit** (Unterricht, `lib/material.ts` ruft `lib/tags.ts` auf). Dadurch funktionieren auch ältere Exportdateien mit dem neuen Schema.
- **Urheberrechtlich geschützte Inhalte als private Importdatei statt ins öffentliche Repo** (Spielesammlung als JSON im App-Exportformat, direkt an den Nutzer geschickt). Das Verfahren war: PDF-Text per Skript parsen, auf Datenmodell abbilden, Ergebnis im Pipeline-Lauf prüfen (Anzahl, doppelte IDs, zu kurze oder zu lange Felder).
- **Smoke-Test mit Playwright, Testdaten direkt per IndexedDB eingespielt.** Schnell und ohne Klickstrecke für die Einrichtung. Dabei fallen falsche Annahmen über das Datenmodell sofort auf (z. B. fehlende Pflichtfelder wie `einschulungsjahr`).
- **Neue Funktion zuerst als reine Funktion in `lib/` mit Test, dann die Oberfläche** (Anwesenheit, Wettkampf-Checkliste, Schlagwörter, Material-PDF). Die Oberfläche bleibt dünn.

## 4. Was ich nicht nochmal machen würde
- **Dateien per Web-Upload ins Repo laden.** Woran erkennbar: viele „Add files via upload“-Commits, ein „Delete japanisch-app directory“ (falscher Unterordner) und ein „Delete test.txt“. Erst mit Git-Push durch Claude wurde die Historie sauber.
- **App ohne Build-Tools in Vanilla JS starten** (Japanisch 1.x: globale Skripte, ZIP-Auslieferung, `VERSION` in `sw.js` von Hand hochzählen). Später nötig: kompletter Umbau auf React/Vite in v2.0 (PR #1, 57 Dateien geändert). Der Lernstand musste dabei kompatibel bleiben.
- **Lektionen zu lang anlegen**: 19 Übungen mit 63–80 Fragen wurden auf 10 Übungen gekürzt (Commit v2.0, ausdrücklicher Nutzerwunsch).
- **Tippfehler im Repo-Namen** („Unterrichtsorganzier“): Die Umbenennung hat Base-Pfad und Home-Bildschirm-App gebrochen (Commit „Pfad an neuen Repo-Namen anpassen“). Auf dem iPhone bedeutet eine neue URL einen leeren Speicher.
- **Build-Artefakte einchecken**: `tsconfig.tsbuildinfo` musste wieder entfernt werden (Commit „Build-Cache aus Versionskontrolle entfernt“).
- **Dexie-Abfragen auf nicht indizierte Felder** (`orderBy('sortierung')` ohne Index) führten zu einem schwarzen Bildschirm (Fix-Commit 3bdaa6e). Seitdem gibt es eine `Fehlergrenze.tsx`.
- **Freie Schlagwörter**: Sie wurden auf 14 feste Tags mit Migration zusammengefasst (Commit 28.11.). **(abgeleitet)** Feste Kategorien von Anfang an vorgeben.
  - Zusatz: Bei importierten Daten (150 Spiele) war die Wucherung am größten. Importierte Rohdaten immer auf die feste Liste abbilden, bevor sie in die App kommen.
- **Direkt in die Datenbank schreiben, während ein Autosave-Hook dieselbe Zeile hält.** Der Hook schreibt später seine ältere Kopie zurück und überschreibt die Änderung (Anwesenheit in der Einheit). Lösung: Änderungen über das `set` des Hooks leiten (Komponente bekommt einen `speichernAls`-Callback).
- **Hooks nach einem frühen `return`.** Alle `useState`, `useLiveQuery` und `useEffect` gehören vor die ersten Abbrüche („Lädt …“, „nicht gefunden“). Abgeleitete Werte danach berechnen.
- **Seitentitel nur als Text.** Für ein klickbares Titelelement (Monatsauswahl) musste `Page.title` auf `ReactNode` erweitert werden. **(abgeleitet)** Titel-Props gleich als `ReactNode` anlegen.
- **Emojis in PDFs.** jsPDF mit Helvetica kann Umlaute und ß, aber keine Emojis. In PDF-Texten darauf verzichten.
- **Feste Zeitfenster in Tests** (z. B. „letzte 7 Tage“): Testdaten relativ zum Stichtag wählen, sonst schlägt der Test an einer Grenze fehl.

## 5. Wiederverwendbare Bausteine
- **Deploy-Workflow** (Tests, Build, Pages): `.github/workflows/deploy.yml` (beide Repos identisch)
- **Vite- und PWA-Konfiguration mit `BASE_PATH`**: `app/vite.config.ts` (beide)
- **UI-Grundbausteine** (Page, Card, Row, Button, TextField, SelectField, Chip, Sheet, `useToast`, `bestaetige`): `Unterrichtsorganizer/app/src/components/ui.tsx`
- **Fehlergrenze** gegen weiße oder schwarze Bildschirme: `Unterrichtsorganizer/app/src/components/Fehlergrenze.tsx`
- **Backup** (Export/Import inklusive Blobs, `persistenterSpeicher`, Dateiname): `Unterrichtsorganizer/app/src/db/backup.ts`
- **Autosave-Hook** (verzögertes Speichern, Cursor springt nicht): `Unterrichtsorganizer/app/src/lib/useAutosave.ts`
- **Datumshilfen** (ISO-Woche, Formatieren, Tage zwischen): `Unterrichtsorganizer/app/src/lib/dates.ts`
- **Feiertage und Ferien** (Sachsen): `Unterrichtsorganizer/app/src/lib/feiertage.ts`, `app/src/data/ferienSachsen.ts`
- **Lokale OCR** (tesseract, Dateien beim Build kopiert): `Unterrichtsorganizer/app/scripts/ocr-dateien.mjs`, `app/src/features/foto/`
- **PDF-Export**: `Unterrichtsorganizer/app/src/lib/materialPdf.ts`
- **Store mit localStorage** (laden, speichern, exportieren, importieren, zurücksetzen): `japanischApp/app/src/core/store.ts`
- **Sprachausgabe und Spracherkennung** mit Stimmen-Fallback und Watchdog: `japanischApp/app/src/core/voice.ts`
- **Wiederholungssystem (SRS)**: `japanischApp/app/src/core/srs.ts`
- **Quiz-Fragetypen** (Auswahl, Tippen, Ordnen, Zuordnen, Karussell …): `japanischApp/app/src/quiz/questions.tsx`, Player in `app/src/player/Player.tsx`
- **Toast ohne Bibliothek**: `japanischApp/app/src/ui/toast.tsx`
- **Anhänge mit Fotos und Dokumenten** (Größenänderung, PDF/Word/Excel bis 20 MB, Öffnen und Teilen): `Unterrichtsorganizer/app/src/components/Anhaenge.tsx`
- **Feste Schlagwortliste mit Regex-Zuordnung und Migration**: `Unterrichtsorganizer/app/src/lib/tags.ts`, `db/seed.ts`
- **Abhak-Liste mit Verknüpfung zu einer Aufgabe** (Material beschaffen/erstellen): `Unterrichtsorganizer/app/src/features/bibliothek/MaterialTab.tsx`
- **Namensliste mit Status und Verhaltenshinweisen, Hinweis in der Folgestunde**: `Unterrichtsorganizer/app/src/features/anwesenheit/AnwesenheitSheet.tsx`, `lib/anwesenheit.ts`
- **Checkliste pro Teilnehmer mit automatischem Abgleich, Kopieren, Schnellauswahl**: `Unterrichtsorganizer/app/src/lib/wettkampf.ts`
- **Mehrfachauswahl-Filter (UND-Verknüpfung)**: `Unterrichtsorganizer/app/src/features/bibliothek/filter.ts`
- **Material-Export als importierbare Datei und als PDF**: `Unterrichtsorganizer/app/src/lib/material.ts`, `lib/materialPdf.ts`
- **Abgleich zweier Geräte über das private Repo `Apps_privat`** (lesen, zusammenführen, schreiben mit `sha`, Konflikt wiederholen, Token-Test, einmaliger Umzug von einem alten Pfad): `Weltreise/app/src/lib/githubSync.ts`, Auslöser in `app/src/store/sync.ts`. Für eine neue App `REPO.pfad` auf den eigenen Ordner setzen.
- **Cloud-Backup für eine einzelne Person** (Japanisch): `Japanisch/app/src/core/cloud.ts`, Test `cloud.test.ts` mit nachgebauter GitHub-API. Gleiches Muster wie Weltreise, aber der Zusammenführen-Teil ist eine einfache Regel für Lernstände (Fortschritt gewinnt).
- **Zusammenführen ohne Server** (pro Datensatz neuer gewinnt, Grabsteine, Checklisten und Einträge einzeln): `Weltreise/app/src/lib/merge.ts`
- **Datei teilen/einlesen mit Vorschau** (Web Share API, Fallback Download): `Weltreise/app/src/features/mehr/MehrPage.tsx`, `lib/datei.ts`
- **Karte mit Globus, Offline-Ersatzstil, deutschen Beschriftungen**: `Weltreise/app/src/features/karte/stil.ts`, `Weltkarte.tsx`
- **Geodaten-Pipeline** (Natural Earth mit mapshaper vereinfachen, Orte, Regionen, Seewege, Prüfungen): `Weltreise/app/scripts/geodaten.mjs`
- **Ortssuche offline plus online (Photon)**, Punkt-in-Polygon, Großkreisbögen, Seewege (A*/Dijkstra): `Weltreise/app/src/lib/orte.ts`, `regionen.ts`, `route.ts`, `seewege.ts`
- **SVG-Diagramme ohne Bibliothek** (Linie mit Fadenkreuz, Säulen mit Tooltip, Fortschrittsbalken): `Weltreise/app/src/components/Diagramme.tsx`
- **Abhak-Liste mit Ergänzen, Umbenennen, Löschen und Abgleich pro Punkt**: `Weltreise/app/src/features/reiseplan/Haken.tsx`

## 6. Unterschiede zwischen den Apps
| Thema | Japanisch | Unterricht | Besser **(abgeleitet)** |
|---|---|---|---|
| Start | Vanilla JS, später Umbau | Konzept, dann React-Gerüst | Unterricht |
| Speicher | localStorage (1 JSON) | Dexie mit Schema-Versionen | Dexie, sobald es Relationen, Bilder oder mehr als ~1 MB gibt |
| Doku | PROJEKT-BACKUP.md (Verlauf) | KONZEPT.md und HANDBUCH.md | beides: Konzept vorab, Backup-Log für Claude |
| UI-Bausteine | CSS-Klassen pro Ansicht | zentrale `components/ui.tsx` | Unterricht |
| Tests | Vitest und Browser-Bot | Vitest (Logik, Backup), Smoke-Tests | Kombination |
| Zielgerät | Android/Chrome | iPhone/Safari | iOS-Einschränkungen immer mitdenken |

Weltreise ordnet sich so ein: Start wie Unterricht (Konzept, Gerüst kopiert), Speicher wie Japanisch (ein JSON in `localStorage`, reicht ohne Fotos), Zielgeräte beide (iPhone und Android), Doku beides (KONZEPT.md und PROJEKT-BACKUP.md), dazu als einzige App ein Abgleich zwischen zwei Personen.

## 7. Checkliste für eine neue App
1. Repo-Namen prüfen, bevor die App installiert wird: Er wird Teil der URL und des Speichers.
2. `docs/KONZEPT.md` anlegen: Zielgerät, Datenschutz, Datenmodell, Phasen. Dazu ein Backup- bzw. Projektdokument für Claude.
3. Gerüst von einer bestehenden App kopieren: `app/` mit React, TS, Vite, PWA und Vitest, dazu `deploy.yml` und `.gitignore` (`node_modules`, `dist`, `*.tsbuildinfo`).
4. GitHub Pages auf **Source: GitHub Actions** stellen und `base` in `vite.config.ts` auf `/<Repo-Name>/` setzen.
5. Speicher bewusst wählen: Dexie bei Relationen oder Bildern, sonst localStorage. Indizes für alle Sortier- und Filterfelder.
6. Backup-Export/-Import und `persistenterSpeicher()` gleich in Phase 1 einbauen.
7. `ui.tsx`, `Fehlergrenze.tsx` und `useAutosave.ts` übernehmen, statt sie neu zu bauen.
8. Fachlogik in `lib/` als reine Funktionen mit Tests. Inhalte als typisierte `data/*.ts`.
9. Nur per Git committen, keine Web-Uploads. Kleine Commits mit sprechender Nachricht.
10. Früh auf dem echten Gerät testen (iOS: kein Ziehen, getrennter Speicher je Home-Bildschirm-App). Kurze Einheiten bevorzugen.
11. Auswahllisten (Schlagwörter, Kategorien) als feste Liste vorgeben, freie Eingabe nur als Ergänzung. Importe auf diese Liste abbilden.
12. Jede spätere Änderung an Standarddaten als einmalige Migration mit Einstellungs-Flag anlegen, damit bestehende Installationen sie bekommen.
13. Urheberrechtlich geschütztes Material nie ins öffentliche Repo, sondern als private Importdatei ausliefern.
14. Daten, die ein Autosave-Hook hält, nur über diesen Hook ändern.
15. Backup, Speicherstand oder Abgleich gebraucht? Zuerst klären, ob die Daten sensibel sind (Personen, Noten, Schüler): Dann **nie** in ein Repo, nur lokaler Datei-Export. Sonst `Apps_privat` nutzen, mit eigenem Ordner und eindeutigem Dateinamen für die App. Kein neues privates Repo anlegen.
16. Nutzen mehrere Personen die App: Abgleich von Anfang an mitdenken (IDs als UUID, `geaendert`/`geaendertVon` an jedem Datensatz, Löschen als Grabstein), auch wenn der Abgleich erst in Phase 2 kommt.
17. Private Daten nie ins öffentliche Repo: `.gitignore` gleich mit `*.xlsx` und den Datenformaten der App anlegen.
18. Die `app-learnings.md` am Ende jedes Projekt-Blocks fortschreiben, nicht erst auf Nachfrage.

## 8. Learnings aus dem Inhaltsausbau (Japanisch, Nov/Dez 2026)
Ergänzt aus der laufenden Arbeit an `japanischApp` (Lektionen c23–c37, Wörterbuch, Werkstatt).
- **Inhalte prüfen wie Code.** Ein kleines Skript (vite-node) liest die Datendateien und meldet: Wörter in Sätzen, Texten und Dialogen, die vorher nie eingeführt wurden; doppelte Wörter über Lektionen hinweg; fehlende Kanji-Einträge. Es fand bei jedem neuen Block Fehler, die Tests nicht sehen. **(abgeleitet)** Bei jeder inhaltsgetriebenen App früh so einen Prüfer bauen.
- **Eindeutige Schlüssel für Lerninhalte.** Karten sind über die Kana-Schreibung identifiziert (`w:<kana>`). Gleichlautende Wörter werden dadurch stillschweigend ignoriert. **(abgeleitet)** Entweder Homographen vermeiden oder von Anfang an eine eigene ID pro Eintrag vergeben.
- **Inhalt in neue Dateien, nicht in alte.** Neue Lektionen kommen als `lessons5.ts`, `lessons6.ts` … und werden in `data/index.ts` registriert. Dadurch bleiben Diffs klein und alte Daten unangetastet.
- **Tests, die Strukturregeln erzwingen.** `slots.test.ts` verlangt pro Lektion 10 Übungen und 18–32 Fragen und baut alle Werkstatt-Einheiten. Neue Inhalte, die gegen die Regeln verstoßen, fallen sofort auf.
- **Browser-Bot als Abnahme nach jedem größeren Schritt.** Spielt alle Lektionen, Werkstatt, Einstufungstest und Ansichten durch und meldet Konsolenfehler. Testbuild dafür mit `BASE_PATH=/` bauen, sonst bleibt die Seite leer (der produktive Base-Pfad ist `/<Repo-Name>/`).
- **Nachschlagewerk früh einplanen.** Sobald eine Lern-App mehr als ~200 Einträge hat, will der Nutzer nachschlagen: Suche über Deutsch, Schrift und Umschrift, Standardfilter „nur Gelerntes“ mit Schalter für alles, Detail mit Beispielsatz und Lernstand. Es nutzt nur vorhandene Daten (`Items`, Lektionen) und braucht keinen neuen Speicher.
- **Kleine Hilfsfunktionen mit Sonderfällen testen.** Die Umschrift (`romaOf`) hat kleines っ (Verdopplung) falsch ausgegeben, bis das Wörterbuch es sichtbar machte. Unit-Test für Sonderfälle ergänzen.
- **Nutzer-Rückmeldungen sind die Roadmap.** Reihenfolge der Wünsche in diesem Projekt: Lektionen kürzen, neue Wörter zuerst einführen, Training ohne Ton, bildhafte Kanji-Lektionen, mehr Wortschatz (Vergleich: ca. 500 Wörter in der Konkurrenz-App), Wörterbuch. **(abgeleitet)** Nach jedem Block kurz die offenen Punkte nennen, damit der Nutzer priorisieren kann.
- **Doku-Routine pro Push.** Jede Version bekommt einen Abschnitt in `PROJEKT-BACKUP.md` (Neues, Zahlen, Offenes) und die README-Zahlen werden angepasst. Der Commit-Text nennt die Inhalte, damit die Historie lesbar bleibt.
- **Datenmodell, das sich bewährt hat (Lern-Apps):** Wort `[kana, kanji, de, emoji]`, Satz als `|`-getrennte Token mit `日本[にほん]`-Lesungen, Lektion als eine Datei-Struktur mit Wörtern, Sätzen, Grammatik, Lesetext, Hörtext und Dialog. Daraus erzeugt der Code alle Übungstypen.

## 9. Learnings aus der Weltreise-App (Dez 2026)
Ergänzt aus `Weltreise` (Versionen 0.1 bis 0.7 an einem Tag, `docs/PROJEKT-BACKUP.md`).
- **Abgleich ohne eigenen Server über ein privates Repo.** Code im öffentlichen Repo (GitHub Pages braucht das im Gratis-Plan), Daten als JSON im privaten Repo (anfangs `Weltreise_privat/reisen.json`, seit 0.7.1 das gemeinsame `Apps_privat/weltreise/reisen.json`). Ein gemeinsamer fine-grained Token, nur für dieses Repo und nur „Contents: Read and write“; die zweite Person braucht kein GitHub-Konto. Ablauf: lesen (mit `sha`) → zusammenführen → schreiben mit altem `sha`; bei 409/422 neu beginnen. Die Git-Historie ist nebenbei ein Backup.
- **Zusammenführen in drei Stufen.** Pro Datensatz gewinnt die neuere Änderung (`geaendert`); was gleichzeitig auf beiden Handys passiert, wird feiner zusammengeführt: Checklisten-Haken pro Punkt, Bewertungen pro Person, Ausgaben/Tagebuch/Lieblingsorte als Vereinigung pro Eintrag. Löschen immer als Grabstein, sonst kommt es beim nächsten Abgleich zurück. Alles als reine Funktion in `merge.ts` mit Tests „beide Handys gleichzeitig“.
- **Dateien von Claude als Importweg für Inhalte.** Reisepläne entstehen im Chat und kommen als `*.weltreise.json` (gleiches Format wie die Sync-Datei) in die App. Wichtig: Eine Datei mit `von: "claude"` muss beim Einlesen als neueste Fassung gelten, sonst wird sie still ignoriert, sobald in der App etwas geändert wurde. In der App ergänzte Punkte (`eigen: true`) überleben eine neue Fassung. Format und ID-Regeln stehen in `docs/PLAN-FORMAT.md`, damit auch ein neuer Chat passende Dateien erzeugt.
- **Einlesen mit Vorschau.** Vor dem Übernehmen zeigen, was sich ändert („Plan: 3 Tage geändert, eure Häkchen bleiben“). Beim Vergleich Zeitstempel ignorieren, sonst meldet jede Datei „geändert“.
- **Geodaten vorher aufbereiten und einchecken.** Skript lädt Natural Earth, vereinfacht mit mapshaper, prüft (Anzahl, doppelte IDs, Namen) und schreibt kompakte Dateien nach `public/geo/`. Große Daten (Regionen 2 MB) erst bei Bedarf laden. Länder immer über ISO-Codes verknüpfen, nie über Namen (im R-Vorgänger scheiterte der Join still an Namensvarianten). Für alte Namen Aliase pflegen.
- **Vereinfachen kann Daten verschlucken.** `-filter-slivers` hat 883 kleine Regionen gelöscht; erst ein Browser-Test fiel darüber. **(abgeleitet)** Nach jedem Vereinfachen zählen, wie viele Flächen leer sind.
- **Freie Daten haben Lücken, Plausibilitätsprüfung einbauen.** Das Seewegenetz verband kleine Inseln mit falschen Linien (Tortola → Antigua 4.252 statt ca. 400 km). Lösung: mehrere nahe Anbindungspunkte und „länger als 3× Luftlinie → einfache Linie“. Ein Test mit einer echten Route (Dubai → Maskat um Musandam herum) sichert das ab.
- **Allowlist der Entwicklungsumgebung beachten.** GeoNames, Kartenkacheln und Photon waren gesperrt; GitHub-Raw und npm gingen. Daten deshalb über GitHub/npm beziehen und für Online-Funktionen einen Offline-Ersatz bauen (Ersatzkartenstil, Offline-Ortsliste).
- **MapLibre-Fallen.** Karte muss `ResizeObserver`/`resize()` bekommen, sonst verzerrt sie nach Größenänderungen. Beschriftungen ohne Glyphen offline nicht möglich → nummerierte Punkte als HTML-Marker. Ein Element mit `position: fixed` bildet einen eigenen Stapelkontext: Sheets gehören außerhalb des Kartencontainers, sonst liegen sie unter der Navigation.
- **Hooks nur auf oberster Ebene einfügen.** Beim automatischen Einfügen landete ein `useEffect` im `load`-Handler der Karte (Marker-Kommentar kam zweimal vor) → React-Fehler #321. **(abgeleitet)** Beim Patchen per Suchen/Ersetzen eindeutige Anker wählen und danach die Konsole im Browser-Test prüfen.
- **Smoke-Tests, die Datum und Uhrzeit festlegen** (`page.clock.setFixedTime`) machen „Heute“-Ansichten, Countdown und „Heute vor X Jahren“ testbar. Zwei Browser-Kontexte gegen eine nachgebaute GitHub-API testen den Abgleich zwischen zwei Handys.
- **Filter-Begriffe mit dem Nutzer klären.** „Nur Franzi“ hieß bei mir „der andere war nie dort“, der Nutzer erwartete zunächst „Franzi war allein dort“. Ein Satz Erklärung pro Filter in der Antwort hat das Missverständnis sofort gelöst.
- **Kleine Freuden machen die App persönlich**: Wunschliste mit verdeckter Bewertung und ❤️ Match, „Heute vor X Jahren“, Jahresrückblick, Valentinstag-Punkte mit ❤️. Kosten wenig Logik, werden aber gern genutzt. **(abgeleitet)**
- **Repo umbenennen oder Ablage verschieben ohne Datenverlust.** Die Adresse steht im Code, nicht im Token. Vorgehen: App liest zuerst den neuen Pfad, fehlt er, einmalig den alten (`altePfade`) und schreibt dann an den neuen Ort. Weil alle Daten zusätzlich lokal liegen, schadet auch eine kurze Lücke zwischen Umbenennen und Update nicht.

## 10. Learnings aus dem Cloud-Backup der Japanisch-App (Dez 2026)
- **Ein Änderungszeitpunkt im Zustand reicht für den Abgleich.** `savedAt` wird bei jedem Speichern gesetzt und steigt streng (`max(jetzt, alt + 1)`), sonst gelten zwei Änderungen in derselben Millisekunde als unverändert. Dazu merkt sich das Gerät die `sha` der zuletzt gesehenen Cloud-Datei. Daraus folgen vier Fälle: nichts geändert, nur lokal geändert (hochladen), nur Cloud geändert (übernehmen), beides (zusammenführen).
- **Ein Abgleich-Speichern braucht einen stillen Weg** (`saveQuiet`), sonst löst der Abgleich selbst wieder einen Upload aus.
- **Der Token gehört nicht in den Datenstand.** Eigener `localStorage`-Schlüssel, damit er weder im Export noch in der Cloud-Datei landet.
- **Zurücksetzen darf die Cloud nicht leeren.** Reset ist nur lokal; der leere Stand wird nicht hochgeladen. Wer die Cloud bewusst ersetzen will, nutzt „Dieses Gerät in die Cloud schreiben“. Die Git-Historie bleibt in jedem Fall als Sicherung.
- **Alle Apps auf `github.io/…` teilen sich den Ursprung** und damit den `localStorage`. Schlüssel immer mit App-Präfix wählen (`jp-…`, `weltreise:…`).
- **Die Hilfsfunktionen für die GitHub-API ließen sich fast unverändert übernehmen** (Base64 mit UTF-8, Lesen mit `sha`, großer Datei-Fallback über Blobs, Fehlertexte, Verbindungstest, der vor einem öffentlichen Repo warnt). **(abgeleitet)** Daraus lohnt sich ein gemeinsames Paket, sobald eine dritte App es braucht.
- **Test mit einer nachgebauten API** (kleines `fetch`-Mock mit sha-Prüfung und Konflikt-Zähler) deckt Erstbackup, neues Gerät, Zusammenführen und Konflikt ohne Netz ab. Ein Browser-Test mit `page.route` auf `api.github.com` prüft die Oberfläche mit zwei Geräten.
- **Apps untereinander verbinden (Weltreise ↔ Notizen, 0.8.0).** Alle Apps liegen unter `philippwagner94.github.io`, Links sind deshalb einfache Pfade (`/Notes/#/…`). Aufgaben klar trennen (Weltreise = Ablauf, Notizen = alle Checklisten) und die Verbindung über **stabile IDs** herstellen (`karibik27`, `karibik27-MMTT`), nie über Titel. Eine App darf den Speicher der anderen nur **lesen** (`localStorage['notizen:daten:v1']`): auf Android teilen sich installierte Apps derselben Domain den Speicher, auf dem iPhone nicht – Anzeigen daraus müssen deshalb optional sein. Neu lesen bei `focus`/`visibilitychange`/`storage`. Die Verbindung in einem eigenen Dokument beschreiben (`Notes/docs/VERBINDUNG-WELTREISE.md`), damit jeder Chat beide Seiten passend baut.

## 11. Learnings aus dem Redesign der Japanisch-App (Dez 2026)
- **Gestaltung aus dem Thema ableiten statt aus Vorlagen.** Für eine Japan-Reise-Lern-App trägt die Bahnhofsbeschilderung: Linienfarben pro Einheit, Lernpfad als Linienplan, das Stationsschild (駅名標) als Kernelement, Ausgangs-Gelb nur für die eine wichtigste Aktion. Vorher fragen (2–3 Richtungen mit ASCII-Skizze zur Auswahl), dann bauen.
- **Ein auffälliges Element, Rest ruhig.** Flache Schilder mit 1-px-Rand statt Karten mit weichem Schatten; der Ring fürs Tagesziel wurde durch einen schlichten Balken ersetzt.
- **Schriften für eine Offline-PWA selbst ausliefern** (`@fontsource/<name>`, nur `latin`-Teilmengen und benötigte Gewichte) und `woff2` in die `globPatterns` von vite-plugin-pwa aufnehmen, sonst fehlt die Schrift offline. Japanische Schrift nicht einbetten (mehrere MB), die Systemschrift reicht.
- **Umgestalten per Overrides am Ende der CSS-Datei** (Tokens austauschen, dann ein klar markierter Abschnitt) ging schnell und risikoarm; mittelfristig gehören die alten Regeln aufgeräumt.
- **Browser-Tests hängen an Klassennamen.** Nach dem Umbau fand der Bot `.lesson` nicht mehr. **(abgeleitet)** Für Tests eigene Attribute wie `data-test="station"` setzen, dann überlebt der Test jedes Redesign.
- **Screenshots in Hell und Dunkel mit festem Teststand** (Lernstand per `localStorage` einspielen) zeigen Layoutfehler sofort, z. B. umbrechende Kennzahlen-Pillen.

## 12. Learnings aus den Knackpunkten der Japanisch-App (Dez 2026)
- **Neben dem linearen Lernpfad braucht eine Lern-App einen Ort für Querschnittsthemen**, die in vielen Lektionen vorkommen und immer wieder verwechselt werden (hier: これ/この/ここ, は/が, に/で …). Aufbau pro Thema: Merksatz, Tabelle, Erklärung, Beispiele, Übungsrunde mit Begründung nach jeder Antwort.
- **Übungen mit nur einer richtigen Antwort schreiben.** Bei Sprache sind oft mehrere Lösungen korrekt (へ statt に, ななじ statt しちじ). Falsche Optionen so wählen, dass sie eindeutig falsch sind, statt eine richtige Alternative als Fehler zu werten.
- **Vorhandene Bausteine wiederverwenden:** Die Übungsrunde nutzt den bestehenden Player und Fragetyp, der Fortschritt einen vorhandenen Speicherbereich mit eigenem Schlüsselpräfix (`kp:`). Dadurch keine Änderung am Datenformat und am Cloud-Abgleich.
- **Inhaltstests prüfen Form, nicht Sprache:** genau eine Lücke, eindeutige Optionen, Begründung vorhanden, Tabellen rechteckig. Die sprachliche Richtigkeit bleibt Handarbeit.
