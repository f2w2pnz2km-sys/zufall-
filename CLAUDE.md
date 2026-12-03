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
3. **Leiter** – eigene Risikoleiter mit Spielgeld (kein echtes Geld, kein 1:1-Nachbau/keine Marke eines Herstellers; Aufbau nach Lukas' Vorlagebild). Hauptleiter groß: 0, 10 … 160, AUSSPIELUNG, 300 … 10.000 (oben breit, unten schmal). Start kostet 10 → Lauflicht über 0–160. Risiko mit fairer Chance (Wert ÷ nächster Wert), 160→Ausspielung 50 %, Ausspielung landet auf 0 oder 300–10.000. Teilen (Unterschied zur Stufe darunter sicher), Karte (verlässt Leiter, Rot/Schwarz ×2 bis 20.000), Nehmen. Ganz oben: Nehmen oder Bonusleiter (Vollbild, Feuer-Optik, 7.000–20.000). Chancen in `ODDS_START`, `ODDS_AUS`, `ODDS_B`; in der App unter „So läuft die Leiter“.
- Zahnrad oben rechts: Einstellungen (Akzentfarbe, Töne an/aus, Drehdauer kurz/normal/lang, Chooser-Zeit als Regler).
- Kreis muss exakt unter dem Finger sitzen: Canvas-Größe jedes Bild über `clientWidth/clientHeight` prüfen, Touch-Position über `bpos()`.
- Unterer Rand: NICHT versuchen, per `screen.height` zu vergrößern – auf Lukas' iPhone war die Leiste dann halb unsichtbar (zurückgenommen). Abstand nach unten nur über `--navb` (Safe-Area) regeln.
- Rausgeworfene werden vergessen, sobald ein neuer Name eingetragen wird (Prüfung beim Verlassen des Eingabefelds, `checkNew()`); ohne neuen Namen bleiben sie zum Zurückholen.
- Service Worker lädt mit `cache:'no-store'`, damit Updates sofort ankommen.
- Beispielnamen (Platzhalter/Standard): Benjamin, Netanyahu.
- Leiste unten: schwebender Balken mit überall gleich runden Ecken (Wunsch von Lukas, nicht mehr der iPhone-Rundung folgen), sitzt knapp über dem Home-Strich (`--navb`, `--navh`), 3 Felder.

## Daten
- Nur lokal im `localStorage`: `zufall-v1-rad` (`text`, `out`), `zufall-v1-tab`, `zufall-v1-prefs` (`acc`, `sound`, `spin`, `wait`), `zufall-v1-leiter` (`v:2`, `bal` Guthaben, `k` Stufe, `amt` Betrag im Kartenrisiko; alter Stand ohne `v` wird ausgezahlt). Datenformat nicht brechen.

## Design
- Immer **dunkles Design**, verspielt und animiert (Nutzer wünscht viel Animation und Glanz).

## Nach Änderungen
Im iPhone-15-Pro-Max-Format testen (Playwright), committen und auf `main` pushen. Nutzer danach erinnern: 1–2 Min. warten, App komplett schließen und neu öffnen.
