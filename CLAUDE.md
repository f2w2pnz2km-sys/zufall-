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
3. **Leiter** – Risikoleiter mit Spielgeld in € (Start 100,00; kein echtes Geld, kein Herstellername/-logo). Beträge nach Lukas' Vorlagebild: 0 · 0,15 · 0,30 · 0,60 · 1,20 · 2,40 · AUSSPIELUNG · 4 · 8 · 12 · 20 · 32 · 52 · 84 · 140. **Jeder Druck entscheidet sofort** (kein Hin-und-her-Blinken): Start 0,10 € → 0,15 oder 0, dann Risiko = eine Stufe hoch oder 0 (faire Chance Wert ÷ nächster Wert). Nur die Ausspielung (ab 2,40) hat ein kurzes Lauflicht über 0 und 4–140. Teilen, Karte (Rot/Schwarz ×2 bis 300), Nehmen. Bei 140: Nehmen oder Bonusleiter 100 · 140 · 180 · 220 · 260 · 300 – 100 sicher, pro Druck hoch (72,5 %), Ende bei 100 oder 300. Beträge intern in Cent (`VAL`, `BONUS`).
- Zahnrad oben rechts: Einstellungen (Akzentfarbe, Töne an/aus, Drehdauer kurz/normal/lang, Chooser-Zeit als Regler).
- Kreis muss exakt unter dem Finger sitzen: Canvas-Größe jedes Bild über `clientWidth/clientHeight` prüfen, Touch-Position über `bpos()`.
- Unterer Rand: NICHT versuchen, per `screen.height` zu vergrößern – auf Lukas' iPhone war die Leiste dann halb unsichtbar (zurückgenommen). Abstand nach unten nur über `--navb` (Safe-Area) regeln.
- Rausgeworfene werden vergessen, sobald ein neuer Name eingetragen wird (Prüfung beim Verlassen des Eingabefelds, `checkNew()`); ohne neuen Namen bleiben sie zum Zurückholen.
- Service Worker lädt mit `cache:'no-store'`, damit Updates sofort ankommen.
- Beispielnamen (Platzhalter/Standard): Benjamin, Netanyahu.
- Leiste unten: schwebender Balken mit überall gleich runden Ecken (Wunsch von Lukas, nicht mehr der iPhone-Rundung folgen), sitzt knapp über dem Home-Strich (`--navb`, `--navh`), 3 Felder.

## Daten
- Nur lokal im `localStorage`: `zufall-v1-rad` (`text`, `out`), `zufall-v1-tab`, `zufall-v1-prefs` (`acc`, `sound`, `spin`, `wait`), `zufall-v1-leiter` (`v:3`, Cent: `bal` Guthaben, `k` Stufe, `amt` Kartenrisiko, `b` Stufe in der Bonusleiter oder -1; ältere Stände werden auf 100,00 zurückgesetzt). Datenformat nicht brechen.

## Design
- Immer **dunkles Design**, verspielt und animiert (Nutzer wünscht viel Animation und Glanz).

## Nach Änderungen
Im iPhone-15-Pro-Max-Format testen (Playwright), committen und auf `main` pushen. Nutzer danach erinnern: 1–2 Min. warten, App komplett schließen und neu öffnen.
