# App-Learnings (übergreifend)

Startpunkt für neue App-Projekte. Stand: 01.12.2026 (ergänzt um Lehren aus Anwesenheit, Wettkampf, Material, Spielesammlung, Schlagwörter).
Quellen: README, Backup- und Konzeptdateien, `package.json`, Ordnerstruktur und Commit-Historie von `japanischApp` und `Unterrichtsorganizer`.
Kennzeichnung: ohne Zusatz = in den Dateien belegt · **(abgeleitet)** = meine Schlussfolgerung daraus.

## 1. Übersicht der Apps
- **日本語 Lern-App**: https://github.com/PhilippWagner94/japanischApp
  - Japanisch-Lern-PWA als Duolingo-Ersatz: 43 Lektionen à 10 Übungen, Wiederholungssystem (SRS), Kanji-Werkstatt, Wörterbuch, Sprachausgabe und Spracherkennung über die Browser-APIs.
  - Stack: React 18, TypeScript, Vite, vite-plugin-pwa. Daten in `localStorage`.
  - Status: aktiv genutzt, Version 2.2 (README, PROJEKT-BACKUP.md).
- **Unterrichtsorganizer**: https://github.com/PhilippWagner94/Unterrichtsorganizer
  - Planungs-PWA für Grundschul-Sport in Sachsen: Jahresplan, Kalender, Klassen, Noten, Spiele, Wettkämpfe, Arbeitszeit, Foto-Import mit lokaler OCR.
  - Stack: React 18, TypeScript, Vite, PWA, Dexie (IndexedDB), jsPDF, tesseract.js.
  - Status: in aktiver Entwicklung (28 Commits seit 26.11.2026). Hauptgerät ist das iPhone (KONZEPT.md).

## 2. Bevorzugter Tech-Stack
- **React 18 + TypeScript (strict) + Vite 5**, Tests mit **Vitest**. In beiden Apps identisch, gleiche Versionen in `app/package.json`.
- **PWA über `vite-plugin-pwa`** (`registerType: 'autoUpdate'`). Damit wird aus „Zum Home-Bildschirm“ eine eigene App, die auch offline läuft.
- **react-router-dom mit HashRouter**. **(abgeleitet)** Der HashRouter wurde gewählt, weil GitHub Pages ohne Server-Rewrites auskommen muss.
- **Hosting: GitHub Pages über GitHub Actions.** Der Workflow `deploy.yml` führt `npm ci`, `npm test` und `npm run build` aus und veröffentlicht dann.
- **Kein Server, kein Login, keine KI-Dienste; alle Daten bleiben lokal.** So in beiden READMEs. Grund: Datenschutz (Schülerdaten) und kostenlos.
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

## 6. Unterschiede zwischen den Apps
| Thema | Japanisch | Unterricht | Besser **(abgeleitet)** |
|---|---|---|---|
| Start | Vanilla JS, später Umbau | Konzept, dann React-Gerüst | Unterricht |
| Speicher | localStorage (1 JSON) | Dexie mit Schema-Versionen | Dexie, sobald es Relationen, Bilder oder mehr als ~1 MB gibt |
| Doku | PROJEKT-BACKUP.md (Verlauf) | KONZEPT.md und HANDBUCH.md | beides: Konzept vorab, Backup-Log für Claude |
| UI-Bausteine | CSS-Klassen pro Ansicht | zentrale `components/ui.tsx` | Unterricht |
| Tests | Vitest und Browser-Bot | Vitest (Logik, Backup), Smoke-Tests | Kombination |
| Zielgerät | Android/Chrome | iPhone/Safari | iOS-Einschränkungen immer mitdenken |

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
