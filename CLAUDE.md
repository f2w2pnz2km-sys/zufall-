# Zufall-App – Hinweise für Claude

Persönliche iPhone-Web-App (PWA) von Lukas. Sprache der App und der Antworten: **Deutsch**, einfach erklärt.

## Aufbau
- `index.html` – die ganze App (HTML, CSS, JS in einer Datei, kein Build-Schritt)
- `sw.js` – Service Worker für Offline-Betrieb. **Bei jeder Änderung `CACHE`-Version hochzählen** (`zufall-vN`). Nur eigene `zufall-`-Caches löschen.
- `manifest.webmanifest`, `icons/` – App-Name „Zufall“ und Logo (vorläufig: buntes Glücksrad; Lukas will noch ein eigenes Bild schicken)
- Online über GitHub Pages: https://f2w2pnz2km-sys.github.io/zufall-/ (Branch `main`, Ordner `/`)

## Bereiche (Leiste unten)
1. **Chooser** – Feld für bis zu 5 Finger (iPhone-Safari liefert Web-Apps max. 5 gleichzeitige Berührungen, beim 6. bricht iOS alle ab – nicht änderbar; Code erlaubt 10 für iPad); liegen alle X s unverändert (einstellbar 2–4 s in 0,25-s-Schritten, Standard 2 s), wird einer zufällig ausgewählt (Scheinwerfer, Konfetti).
2. **Glücksrad** – pro Zeile ein Feld; nach dem Drehen „Drin lassen“ oder „Rausschmeißen“; Mischen; Rausgeworfene einzeln oder alle zurückholen.
3. **Leiter** – Risikoleiter mit Spielgeld (kein echtes Geld, kein Herstellername/-logo). Guthaben 10,00 €; sind sie weg: „Verloren“ + Knopf „Neu spielen“ (lädt 10,00 €). Stufen wie Lukas' Vorlagebild plus Startstufe 10: 0 · 10 · 15 · 30 · 60 · 120 · 240 · AUSSPIELUNG · 4⁰⁰ · 8⁰⁰ · 12⁰⁰ · 20⁰⁰ · 32⁰⁰ · 52⁰⁰ · 84⁰⁰ · 140⁰⁰ (kleine Beträge als Cent-Zahl, große mit kleinen „00“, `lab()`). Nach dem Start erst einmal DRÜCKEN, vorher sind Nehmen, Teilen und Karte gesperrt (`LD.pr`). Einsatz wählbar (10 · 15 · 30 · 60 · 120 · 240, über „•••“ zusätzlich 4⁰⁰ … 84⁰⁰; nur was das Guthaben hergibt, `LD.sk`) = Startstufe, man startet genau dort. **Licht springt ständig hin und her** zwischen nächster Stufe und 0 (`wobble()`), DRÜCKEN entscheidet sofort. Chance = Wert ÷ nächster Wert × 1,2 (aus 50 % werden 60 %, max. 85 %), Bonusleiter 80 % pro Druck. **Wahrscheinlichkeiten werden nirgends angezeigt** (Wunsch von Lukas). Ausspielung (ab 240) mit kurzem Lauflicht, landet **nie auf 0**, nur 4,00 bis 140 (je höher desto seltener). **Oben (ab 4,00) kein Fall auf 0**: Verlieren = gleicher Abstand nach unten wie nach oben (20 → 32 oder 8; gibt es den Betrag nicht, nächste Stufe darüber, z. B. 84 → 140 oder 32; `downK()`), Chance oben sinkt pro Stufe (`P_TOP`: 4→8 55 %, 8→12 52 %, 12→20 49 %, 20→32 45 %, 32→52 42 %, 52→84 38 %, 84→140 35 %) – nachgerechnet: von 84 erreicht man 140 in ~42 %, von 52 in ~20 % (Lukas wollte unter 50 %). Unten (bis 240) bleibt „×2 oder 0“. Teilen, Karte (Rot/Schwarz ×2 bis max. 140 wie die Leiter; „Zur Leiter“ geht immer: höchste Stufe ≤ Betrag, Rest aufs Guthaben, `ladFloor()`), Nehmen. Bei 140: Nehmen oder Bonusleiter 100 · 140 · 180 · 220 · 260 · 300: Start bei den gewonnenen 140 (nicht bei 100), pro Druck eine Stufe hoch oder runter (140 → 180 oder 100), fällt man auf 100 = sofort Ende, 100 gewonnen (weniger als 100 geht nicht); „Nehmen“ erst nach dem ersten Druck (`LD.bp`); Chancen `P_BONUS` 50→40 %. Leiter muss samt DRÜCKEN-Knopf ohne Scrollen passen.
- Zahnrad oben rechts: Einstellungen (Akzentfarbe, Töne an/aus, Drehdauer kurz/normal/lang, Chooser-Zeit als Regler, „App zurücksetzen“ mit Rückfrage: leert Glücksrad-Namen + Rausgeworfene, Leiter wieder 10,00 €; Einstellungen bleiben).
- Kreis muss exakt unter dem Finger sitzen: Canvas-Größe jedes Bild über `clientWidth/clientHeight` prüfen, Touch-Position über `bpos()`.
- Unterer Rand: NICHT versuchen, per `screen.height` zu vergrößern – auf Lukas' iPhone war die Leiste dann halb unsichtbar (zurückgenommen). Abstand nach unten nur über `--navb` (Safe-Area) regeln.
- Rausgeworfene werden vergessen, sobald ein neuer Name eingetragen wird (Prüfung beim Verlassen des Eingabefelds, `checkNew()`); ohne neuen Namen bleiben sie zum Zurückholen.
- Service Worker lädt mit `cache:'no-store'`, damit Updates sofort ankommen.
- Beispielnamen (Platzhalter/Standard): Benjamin, Netanyahu.
- Leiste unten: schwebender Balken mit überall gleich runden Ecken (Wunsch von Lukas, nicht mehr der iPhone-Rundung folgen), sitzt knapp über dem Home-Strich (`--navb`, `--navh`), 3 Felder.

## Daten
- Nur lokal im `localStorage`: `zufall-v1-rad` (`text`, `out`), `zufall-v1-tab`, `zufall-v1-prefs` (`acc`, `sound`, `spin`, `wait`), `zufall-v1-leiter` (`v:4`, Cent: `bal` Guthaben, `k` Stufe, `amt` Kartenrisiko, `b` Stufe in der Bonusleiter oder -1; ältere Stände werden auf 10,00 zurückgesetzt). Datenformat nicht brechen.

## Design
- Immer **dunkles Design**, verspielt und animiert (Nutzer wünscht viel Animation und Glanz).

## Nach Änderungen
Im iPhone-15-Pro-Max-Format testen (Playwright), committen und auf `main` pushen. Nutzer danach erinnern: 1–2 Min. warten, App komplett schließen und neu öffnen.

- Testgeld: einmalig 5.000 € über Merker `zufall-v1-test5000` (Lukas will es vorerst behalten – nicht entfernen, solange er nicht fragt).
